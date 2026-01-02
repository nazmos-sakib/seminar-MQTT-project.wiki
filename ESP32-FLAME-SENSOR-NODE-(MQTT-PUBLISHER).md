## 1. Hardware Layer
### 1.1 Components
* ESP32-WROOM / ESP32-DevKit 
* Flame sensor module (digital output preferred)
* 3.3 V supply 
> [!WARNING]
> Do not power flame sensor at 5 V unless level-shifted

### 1.2 Wiring
| Flame Sensor Pin | ESP32 Pin |
| ---------------- | --------- |
| VCC              | 3.3 V     |
| GND              | GND       |
| DO (Digital Out) | GPIO 18   |

## 2. ESP32 Development Environment
### 2.1 Install Arduino IDE + ESP32 Core
* Arduino IDE ≥ 2.x
* Board Manager → install ESP32 by Espressif Systems

### 2.2 Required Libraries

Install via Library Manager:

* PubSubClient (MQTT)
* ArduinoJson

## 3. System Design Decisions 
| Choice             | Reason                     |
| ------------------ | -------------------------- |
| Wi-Fi STA only     | Deterministic connectivity |
| MQTT QoS 1         | Guaranteed delivery        |
| Retained emergency | Relay nodes get last state |
| JSON payload       | Structured extensibility   |
| Non-blocking loop  | Watchdog safety            |

## 4. MQTT Topic and Identity
Node Identity
```text
Machine ID: machine01
Node ID: sensor_flame_01
```

Topics Used
```text
factory/machine01/telemetry
factory/machine01/alerts
factory/machine01/status
```