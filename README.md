# 🚗 IoT-Enhanced Road Safety System
*Real-Time Hazard Detection & Collision Avoidance using Arduino Nano 33 IoT, ESP32-C3 & MQTT*

This project builds a distributed IoT road-safety system capable of detecting hazardous curves and slopes in real time. It uses ultrasonic sensing, MQTT-based communication, and dual microcontroller nodes to monitor and transmit distance data across locations.

The system provides remote situational awareness, real-time warnings, and device-to-device communication using MQTT and Telegraf pipelines.

## 🔧 **Key Features**

Real-time obstacle/distance detection using ultrasonic sensors

Local display on OLED-1 (Arduino Nano 33 IoT node)

Remote display on OLED-2 (ESP32-C3 node)

End-to-end MQTT communication pipeline

Telegraf data logging and forwarding

Embedded C/C++ based firmware for both microcontrollers

Multi-node architecture for distributed safety monitoring

## 📡 **System Architecture**

![Block Diagram](https://www.linkedin.com/in/arya-chandrawanshi/details/projects/1557259656/multiple-media-viewer?profileId=ACoAADWTCr8ByM0Kch8XgZjoaautjyjLOXIjhy4&treasuryMediaId=1736724047779&type=IMAGE&lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_media_list_details_modal%3B%2F4zo61x4T8ibkf9b7TtJLg%3D%3D)

## 🛠 **Hardware Components**

Arduino Nano 33 IoT

ESP32-C3 Development Board

Ultrasonic Sensor (HC-SR04)

OLED Displays (SSD1306)

MQTT Broker (Mosquitto)

Telegraf for data logging

## 🔄 **Data Flow**

Ultrasonic sensor measures distance

Arduino Nano 33 IoT processes sensor input

Distance displayed on OLED-1

Arduino publishes data to MQTT broker

Telegraf logs & forwards MQTT data

ESP32-C3 subscribes and receives data

Data displayed on OLED-2 for remote monitoring

![Data Flow]([images/data_flow.png](https://media.licdn.com/dms/image/v2/D4D2DAQHtSjuBaLZEdQ/profile-treasury-image-shrink_800_800/profile-treasury-image-shrink_800_800/0/1736723313412?e=1763935200&v=beta&t=2Wk5AYKJdu3_Gt6I82bC2QpD2orto_ReWs54cMSDpJA))

## ⚙️ **System Development Workflow**
1️⃣ Sensor Testing

Verified ultrasonic sensor accuracy using Arduino IDE serial output.

2️⃣ Sensor Integration

Connected the sensor to Arduino Nano 33 IoT and displayed readings on OLED-1.

3️⃣ Real-Time Data Collection

Processed distance data and updated OLED for instant feedback.

4️⃣ MQTT Transmission

Published distance measurements to MQTT broker for wireless transmission.

5️⃣ Telegraf Logging

Logged MQTT messages for data aggregation and reliability checks.

6️⃣ ESP32-C3 Retrieval

Subscribed to MQTT topic, received data, formatted output.

7️⃣ Remote Display

Displayed synchronized readings on OLED-2 for remote situational awareness.

## 🖼 **Images & Output Screens**

![Setup Image]([images/setup.jpg](https://media.licdn.com/dms/image/v2/D4D2DAQHtSjuBaLZEdQ/profile-treasury-image-shrink_800_800/profile-treasury-image-shrink_800_800/0/1736723313412?e=1763935200&v=beta&t=2Wk5AYKJdu3_Gt6I82bC2QpD2orto_ReWs54cMSDpJA))

![Output OLED]([images/output_oled.jpg](https://media.licdn.com/dms/image/v2/D4D2DAQEZk6SMBBzRzg/profile-treasury-image-shrink_800_800/profile-treasury-image-shrink_800_800/0/1736723294593?e=1763935200&v=beta&t=4QaagtPmbPYdPriaRKO75ltH1g81xYr3qzmWRTRyhSw))

![Telegraf Log]([images/telegraf.png](https://media.licdn.com/dms/image/v2/D4D2DAQF0214u_gfhYg/profile-treasury-image-shrink_800_800/profile-treasury-image-shrink_800_800/0/1736723277611?e=1763935200&v=beta&t=g1uF73mSuXwSPZQsCyjBc72veIC2BqrcGAIkqR2j8tA))

## 🎥 **Demo Video**

[▶️ Watch Demo Video]((https://drive.google.com/file/d/1m4aW_Lvw3T7ZtSN38elrjcLQm01NmuEU/view))

## 🧠 **Technical Stack**

Languages: Embedded C, C++

Microcontrollers: Arduino Nano 33 IoT, ESP32-C3

Protocols: MQTT, I2C, SPI

Tools: Arduino IDE, Telegraf, Mosquitto MQTT

Displays: SSD1306 OLED Modules

## 📂 **Repository Structure**
```
iot-road-safety/
 ├── arduino_nano_33_iot/         # Firmware for sensor node
 ├── esp32_c3_node/               # Firmware for remote display node
 ├── images/                      # Diagrams, setup photos, outputs
 ├── documentation/
 │     ├── block_diagram.png
 │     ├── data_flow.png
 │     └── system_notes.pdf
 ├── README.md
 └── LICENSE
```

## 🚀 **Future Improvements**

Add GPS for location-based hazard reporting

Add buzzer/alert system

Cloud dashboard using InfluxDB + Grafana

Multi-sensor fusion for improved accuracy
