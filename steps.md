### High-Level Architecture (Textual)

```
[Sensors] → ESP32 Sensor Node ──MQTT──▶ Raspberry Pi (Broker + Analytics)
                                       │
                                       └──MQTT──▶ ESP32 Relay Node → Machine Power
```
```
+-------------+       +-------------+       +-------------+
|  Sensor A   | --->  |             | --->  | Dashboard   |
|  (ESP32)    |       |   MQTT      |       | (Web App)   |
+-------------+       |   Broker    |       +-------------+
                      | (Mosquitto) |
+-------------+       |             | --->  +-------------+
|  Sensor B   | --->  |             |       | Database    |
|  (ESP32)    |       |             |       +-------------+
+-------------+       +-------------+
```