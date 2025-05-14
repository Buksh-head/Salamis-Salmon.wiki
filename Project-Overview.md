# Description
aa

# Block Diagram
![image](https://github.com/user-attachments/assets/764116a6-9bf4-4c92-abf7-20502f6e24d0)

## Flow charts
### Base Node
![image](https://github.com/user-attachments/assets/0a10bd2c-b1df-495d-a97e-f6cf7797fe65)

### Mobile Node
![image](https://github.com/user-attachments/assets/71e62679-5797-4b84-9068-aa4558d27f0e)

### Sensor Node
![image](https://github.com/user-attachments/assets/f68a2e1d-6365-4dc5-ab59-7845604cec45)

### Wifi Communication 
![image](https://github.com/user-attachments/assets/e0a0cd2e-b588-49ad-8e5b-45743bfd01ff)

# DIKW Pyramid Abstraction
**Data:** Raw sensor readings 

**Information:** Timestamped and geotagged data logs

**Knowledge:** Heatmaps showing gas build-up or unstable areas and Web Dashboard showing sensor readings.

**Wisdom:** Emergency teams prioritise zones base

# Project Management
```mermaid
---
config:
  theme: neo
---
gantt
    title CSSE4011 Project Timeline (Starting May 12, 2025)
    dateFormat  YYYY-MM-DD
    excludes    weekends
    section Planning
    Research and Planning                    :done, 2025-05-12, 3d
    Initial System Design                    :active, 2025-05-15, 2025-05-18
    Project Milestone Prep                   :2025-05-15, 2025-05-16

   
```mermaid
---
config:
  theme: neo
---
gantt
    title CSSE4011 Project Timeline (Starting May 12, 2025)
    dateFormat  YYYY-MM-DD
    excludes    weekends

    section Planning
    Research and Planning                    :done, 2025-05-12, 3d
    System Design + Architecture             :active, 2025-05-15, 2025-05-18
    Project Milestone Preparation            :2025-05-15, 2025-05-15

    section Sensor System
    BLE Sensor Node Setup                    :2025-05-19, 2d
    GPS Integration                          :2025-05-21, 2d
    Sensor Data Logging                      :2025-05-23, 2d

    section Actuator System (Heatmap)
    Data Aggregation                         :2025-05-26, 1d
    Heatmap Algorithm Development            :2025-05-27, 1d 

    section Communications and UI
    BLE to Base Node Communication           :2025-05-21, 2d
    MQTT Setup and Testing                   :2025-05-26, 2d
    Web Dashboard UI                         :2025-05-27, 2d

    section Milestones
    Project Milestone Presentation           :milestone, 2025-05-15, 0d
    Submission                               :milestone, 2025-05-30, 0d
```

# System Integration
* ** SAM-M8Q (GPS Board):** UART
* **AWR1843 mmWave Boost Radar:** SPI
* **Thingy52 - BME680, Temperature and Humidity sensor:** I2C

# Wireless Network Communications
## Network Topology
The system uses a hierarchical star topology with a mobile relay:

Sensor Nodes communicate via Bluetooth Low Energy (BLE) to a mobile node.

The mobile node then forwards the data to a Base Node via Bluetooth.

The Base Node connects to the Web Dashboard via Wi-Fi and publishes data using MQTT.

## IoT Protocols Used
**Wi-Fi (for base node communication):** This will be the primary protocol for communication between the base node and the web dashboard.

**Bluetooth Low Energy (BLE):** BLE will be used to transmit data from each sensor node to the Mobile node (Thingy52) and then to the base node (M5 Core 2). 

**MQTT Protocol:** MQTT (Message Queuing Telemetry Transport) will be used as the message protocol to publish sensor data to the web dashboard. 

## Data Rate Requirements
**Wi-Fi:** For communication between the base node and web dashboard, the data rate requirement can be modest (a few KB/s). This is enough for sending data logs or sensor readings, such as temperature, humidity, or gas concentrations. Assuming an update rate of 5 seconds and future proofing for more nodes, a rate of 0.95 kbps can be used.

**Bluetooth:** For Bluetooth communication, BLE supports low data rates. 0.2 kbps per Sensor Node to Mobile Node will be used based on a update rate of every 5 seconds. 0.8 kbps from Mobile Node to Base node based on an update rate of 5 seconds.



# Deliverables and Key Performance Indicator
1. Mobile Node with BLE: Less then 2s average connection time to sensor nodes; 
2. Environmental Heatmap & Activity Dashboard: Updates within 5s of new data received; supports visualisation of atleast 2 sensor nodes.
3. Web Based Dashboard: Accessible in real-time, can visualise all sensor data.
4. Sensor reading accuracy: Within +-5% calibrated reference on datasheet
5. BLE broadcast interval: Broadcasts atleasts once every 5 seconds +- 10%.
6. Sensor Node: The GPS allows accurate geotagging within +- 3m.

## Algorithms schemes used

# Equipment
* Thing52
* M5 Core2
* SAM-M8Q (GPS Board)
* WR1843 mmWave Boost Radar
* 2 x nrf52840 DK
* laptop for web-dashboard
