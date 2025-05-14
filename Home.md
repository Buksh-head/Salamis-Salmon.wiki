## Project Title
Disaster Relief Sensor Mapping - The system is designed to collect critical environmental and structural data from sensor nodes deployed throughout the area.

## Team Members
### Hamza Khurram - 
Responsible for blockchain + bluetooth from sensor node to thing52?

### Adnaan Buksh - 47435568
Responsible for heatmap + gps integration?

### Jeremy Tatham - 
Responsible for WiFi communication between M5 Core2 and web-dashboard, Bluetooth communication  between Thing52 and base node, sensor integration on sensor node.

## Project Descriptions

### Project Block Diagram
![image](https://github.com/user-attachments/assets/764116a6-9bf4-4c92-abf7-20502f6e24d0)

### Flow charts

#### Base Node
![image](https://github.com/user-attachments/assets/0a10bd2c-b1df-495d-a97e-f6cf7797fe65)

#### Mobile Node
![image](https://github.com/user-attachments/assets/71e62679-5797-4b84-9068-aa4558d27f0e)


#### Sensor Node
![image](https://github.com/user-attachments/assets/f68a2e1d-6365-4dc5-ab59-7845604cec45)





### DIKW Pyramid Abstraction
Data: Raw sensor readings 

Information: Timestamped and geotagged data logs

Knowledge: Heatmaps showing gas build-up or unstable areas and Web Dashboard showing sensor readings.

Wisdom: Emergency teams prioritise zones base

### Sensor Integration
SAM-M8Q (GPS Board): UART
AWR1843 mmWave Boost Radar: SPI
Thingy52 - BME680, Temperature and Humidity sensor: I2C

### Wireless Network Communications
## Network Topology
The system uses a hierarchical star topology with a mobile relay:

Sensor Nodes communicate via Bluetooth Low Energy (BLE) to a mobile node.

The mobile node then forwards the data to a Base Node via Bluetooth.

The Base Node connects to the Web Dashboard via Wi-Fi and publishes data using MQTT.

## IoT Protocols Used
Wi-Fi (for base node communication): This will be the primary protocol for communication between the base node and the web dashboard.

Bluetooth Low Energy (BLE): BLE will be used to transmit data from each sensor node to the Mobile node (Thingy52) and then to the base node (M5 Core 2). 

MQTT Protocol: MQTT (Message Queuing Telemetry Transport) will be used as the message protocol to publish sensor data to the web dashboard. 

## Data Rate Requirements
Wi-Fi: For communication between the base node and web dashboard, the data rate requirement can be modest (a few KB/s). This is enough for sending data logs or sensor readings, such as temperature, humidity, or gas concentrations. Assuming an update rate of 5 seconds and future proofing for more nodes, a rate of 0.95 kbps can be used.

Bluetooth: For Bluetooth communication, BLE supports low data rates. 0.2 kbps per Sensor Node to Mobile Node will be used based on a update rate of every 5 seconds. 0.8 kbps from Mobile Node to Base node based on an update rate of 5 seconds.


## Wifi Communication 
![image](https://github.com/user-attachments/assets/e0a0cd2e-b588-49ad-8e5b-45743bfd01ff)


### Deliverables and Key Performance Indicators
1. Mobile Node with BLE: Less then 2s average connection time to sensor nodes; 
2. Environmental Heatmap & Activity Dashboard: Updates within 5s of new data received; supports visualisation of atleast 2 sensor nodes.
3. Web Based Dashboard: Accessible in real-time, can visualise all sensor data.
4. Sensor reading accuracy: Within +-5% calibrated reference on datasheet
5. BLE broadcast interval: Broadcasts atleasts once every 5 seconds +- 10%.
6. Sensor Node: The GPS allows accurate geotagging within +- 3m.


# Equipment
Thing52, M5 Core2, SAM-M8Q (GPS Board), WR1843 mmWave Boost Radar, 2 x nrf52840 DK, laptop for web-dashboard