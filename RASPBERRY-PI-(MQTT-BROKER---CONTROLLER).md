## 1. Raspberry Pi Base Preparation
### 1.1 OS and System Hardening
Using Raspberry Pi OS Lite (64-bit).

``` bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y \
  mosquitto \
  mosquitto-clients \
  python3-pip \
  python3-venv \
  sqlite3 \
  ufw
```
Enable basic firewall (industrial baseline):
``` bash
sudo ufw allow ssh
sudo ufw allow 8883/tcp   # MQTT TLS
sudo ufw enable
```

## 2. Mosquitto MQTT Broker Configuration
### 2.1 Disable Anonymous Access (Critical)

* Edit config file:

```bash
sudo nano /etc/mosquitto/mosquitto.conf
```

* Replace contents with:
```txt
# Persistence
persistence true
persistence_location /var/lib/mosquitto/

# Logging
log_dest file /var/log/mosquitto/mosquitto.log
log_dest syslog
log_type error
log_type warning
log_type notice

# Listener
listener 8883
protocol mqtt

# Security
allow_anonymous false
password_file /etc/mosquitto/passwd

# Include additional configs
include_dir /etc/mosquitto/conf.d

```
* Create the password file and add a user (replace username with your desired username):
```bash
sudo mosquitto_passwd -c /etc/mosquitto/passwd username
```

>  The -c flag creates a new file. <br>
>  You will be prompted to enter a password for the user.

> [!NOTE]
> Only use -c the first time. If you want to add more users later, do not use -c, because it will overwrite the existing file:

```bash
sudo mosquitto_passwd /etc/mosquitto/passwd anotheruser
```

* Permissions
  
    The password file must be readable only by the Mosquitto user. Correct permissions:
```bash
sudo chown root:mosquitto /etc/mosquitto/passwd
sudo chmod 640 /etc/mosquitto/passwd
``` 

* Restart broker:
```bash
sudo systemctl restart mosquitto
sudo systemctl enable mosquitto
```

### 2.2 Create MQTT Users (Per-Node Credentials)
```bash
sudo mosquitto_passwd /etc/mosquitto/passwd sensor_machine01
sudo mosquitto_passwd /etc/mosquitto/passwd relay_machine01
sudo mosquitto_passwd /etc/mosquitto/passwd controller
```

### 2.3 ACL Enforcement (Topic Isolation)

* Create ACL(Access Control List) file:
```bash
sudo nano /etc/mosquitto/acl
``` 


> Example:

```txt
user sensor_machine01
topic write factory/machine01/telemetry
topic write factory/machine01/alerts
topic write factory/machine01/status

user relay_machine01
topic read  factory/machine01/alerts
topic read  factory/machine01/commands
topic write factory/machine01/status

user controller
topic read factory/+/telemetry
topic read factory/+/alerts
topic read factory/+/status
topic write factory/+/commands
```

* Update Mosquitto config:
```bash
sudo nano /etc/mosquitto/mosquitto.conf
```
> Add this line to your Mosquitto configuration:

```text
acl_file /etc/mosquitto/acl
```

* Restart:
```bash
sudo systemctl restart mosquitto
```

* Verify ACLs Are Working. 
Example test:
```bash
mosquitto_pub -u sensor_machine01 -P password \
-t factory/machine02/telemetry -m "test"
```

## 3. MQTT TLS (Strongly Recommended)

### 3.1 Generate certificates (simplified local CA):

```bash
mkdir -p /etc/mosquitto/certs && cd /etc/mosquitto/certs
openssl genrsa -out ca.key 2048
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt
```

* Broker cert:
```bash
openssl genrsa -out broker.key 2048
openssl req -new -key broker.key -out broker.csr
openssl x509 -req -in broker.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out broker.crt -days 365
```

### 3.2 Permissions Matter (Critical)
* Mosquitto runs as user mosquitto.
Ensure it can read the certificates:

```bash
sudo chown -R root:mosquitto /etc/mosquitto/certs
sudo chmod 750 /etc/mosquitto/certs
sudo chmod 640 /etc/mosquitto/certs/*
```

### 3.3 Add TLS configuration in Mosquitto config:
```bash
sudo nano /etc/mosquitto/mosquitto.conf
```
> Add this line to your Mosquitto configuration:

```text
cafile /etc/mosquitto/certs/ca.crt
certfile /etc/mosquitto/certs/broker.crt
keyfile /etc/mosquitto/certs/broker.key
```

* Restart broker.
```bash
sudo systemctl restart mosquitto
```

### 3.4 Verify TLS Is Actually Active
3.4.1 Check listening ports
```bash
ss -ltnp | grep mosquitto
```

You should see:
> LISTEN 0 128 0.0.0.0:8883

3.4.2 Test TLS connection
```bash
mosquitto_sub \
-h localhost \
-p 8883 \
--cafile /home/pi/mqtt_certs/ca.crt \
-u controller \
-P <password> \
-t factory/#
```

If it connects:
> * TLS is working.  
> * Certificates are correct.   
> * ACLs are still enforced.   

## 4. Database Layer (Telemetry Storage)

For clarity and robustness, start with SQLite (InfluxDB can be swapped later).

```bash
sqlite3 factory.db
```

```sql
CREATE TABLE telemetry (
    machine_id TEXT,
    timestamp TEXT,
    hall_rms REAL,
    smoke_ppm REAL,
    temperature REAL,
    flame INTEGER
);

CREATE TABLE alerts (
    machine_id TEXT,
    timestamp TEXT,
    severity TEXT,
    type TEXT
);

CREATE TABLE node_status (
    node_id TEXT,
    last_seen TEXT,
    status TEXT
);

```

* Exit SQLite.

## 5. Python Controller Service (Core Logic)
### 5.1 Python Environment

```bash
python3 -m venv iiot_env
source iiot_env/bin/activate
pip install paho-mqtt
```

### 5.2 MQTT Controller Skeleton

* Create `controller.py`:

```python
import json
import sqlite3
import time
from datetime import datetime
import paho.mqtt.client as mqtt

BROKER = "localhost"
PORT = 8883
DB = "factory.db"

def db_connect():
    return sqlite3.connect(DB)

def on_connect(client, userdata, flags, rc):
    client.subscribe("factory/+/telemetry")
    client.subscribe("factory/+/alerts")
    client.subscribe("factory/+/status")

def on_message(client, userdata, msg):
    topic = msg.topic.split("/")
    machine_id = topic[1]
    payload = json.loads(msg.payload.decode())

    if topic[2] == "telemetry":
        store_telemetry(machine_id, payload)
    elif topic[2] == "alerts":
        handle_alert(machine_id, payload)
    elif topic[2] == "status":
        update_status(machine_id, payload)

def store_telemetry(machine, data):
    with db_connect() as conn:
        conn.execute(
            "INSERT INTO telemetry VALUES (?,?,?,?,?,?)",
            (
                machine,
                data["timestamp"],
                data["hall_rms"],
                data["smoke_ppm"],
                data["temperature_c"],
                int(data["flame"])
            )
        )

def handle_alert(machine, alert):
    with db_connect() as conn:
        conn.execute(
            "INSERT INTO alerts VALUES (?,?,?,?)",
            (
                machine,
                alert["timestamp"],
                alert["severity"],
                alert["type"]
            )
        )

    if alert["severity"] == "EMERGENCY":
        publish_shutdown(machine, alert["type"])

def publish_shutdown(machine, reason):
    topic = f"factory/{machine}/commands"
    payload = {
        "command": "SHUTDOWN",
        "reason": reason,
        "timestamp": datetime.utcnow().isoformat()
    }
    client.publish(topic, json.dumps(payload), qos=1)

def update_status(machine, status):
    with db_connect() as conn:
        conn.execute(
            "INSERT OR REPLACE INTO node_status VALUES (?,?,?)",
            (machine, status["timestamp"], status["status"])
        )

client = mqtt.Client()
client.username_pw_set("controller", "PASSWORD")
client.tls_set(ca_certs="ca.crt")

client.on_connect = on_connect
client.on_message = on_message

client.connect(BROKER, PORT)
client.loop_forever()
```


## 6. Heartbeat Monitoring (Fail Detection)

* Add heartbeat timeout logic:

```python
HEARTBEAT_TIMEOUT = 30

def monitor_nodes():
    while True:
        now = time.time()
        with db_connect() as conn:
            rows = conn.execute("SELECT node_id, last_seen FROM node_status")
            for node, ts in rows:
                if now - parse(ts) > HEARTBEAT_TIMEOUT:
                    publish_shutdown(node, "HEARTBEAT_LOST")
        time.sleep(5)

```

Run this in a background thread.

## 7. Systemd Service (Industrial Practice)

* Create service:

```bash
sudo nano /etc/systemd/system/iiot-controller.service
```


```bash
[Unit]
Description=IIoT Controller
After=network.target mosquitto.service

[Service]
ExecStart=/home/pi/iiot_env/bin/python controller.py
Restart=always
User=pi

[Install]
WantedBy=multi-user.target

```

* Enable:

```bash
sudo systemctl daemon-reexec
sudo systemctl enable iiot-controller
sudo systemctl start iiot-controller
```

## 8. Validation (Before ESP32)

* Test publish:

```bash
mosquitto_pub -u sensor_machine01 \
  -t factory/machine01/telemetry \
  -m '{"timestamp":"2025-01-01","hall_rms":2.3,"smoke_ppm":120,"temperature_c":55,"flame":false}'
```


* Verify DB entry:

```bash
sqlite3 factory.db "SELECT * FROM telemetry;"
```