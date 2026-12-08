# IoT-Base-Hostel-WaterLevel-Monitoring-Use-ESP8266-KiwisioT
 An IoT-based water tank monitoring system using ESP8266 NodeMCU, HC-SR04 ultrasonic sensor, and KiwisIoT cloud dashboard to monitor water level remotely.
# iot-based-hostel-water-level-monitoring-using-esp8266-and-kiwisiot

**Description:** An IoT-based water tank monitoring system using ESP8266 NodeMCU, HC-SR04 ultrasonic sensor, and KiwisIoT cloud dashboard to monitor water level remotely.

# IoT-Based Hostel Water Level Monitoring Using ESP8266 and KiwisIoT

## About

The IoT-Based Hostel Water Level Monitoring System is designed to monitor the water level in hostel overhead tanks using an ESP8266 NodeMCU and an HC-SR04 ultrasonic sensor.

The ultrasonic sensor measures the distance between the sensor and the water surface. The ESP8266 calculates the water level percentage and sends the sensor information to the KiwisIoT cloud dashboard through Wi-Fi.

Users can remotely monitor the water tank's distance, water level percentage, and tank status using the dashboard.

## Features

- Real-time water level monitoring
- Ultrasonic distance measurement
- Water level percentage calculation
- LOW, MEDIUM, and HIGH status classification
- Wi-Fi-based cloud communication
- KiwisIoT dashboard integration
- Remote water tank monitoring

## Hardware Components

| Component | Quantity |
|---|---:|
| ESP8266 NodeMCU | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| Breadboard | 1 |
| Jumper Wires | As required |
| 1kΩ Resistor | 1 |
| 2kΩ Resistor | 1 |
| USB Cable / 5V USB Supply | 1 |
| Water Tank | 1 |

## Software Requirements

- Arduino IDE
- ESP8266 Board Package
- KiwisIoT Arduino Library
- KiwisIoT Account
- Wi-Fi Connection

## Circuit Connections

| HC-SR04 | ESP8266 NodeMCU |
|---|---|
| VCC | VIN (5V) |
| GND | GND |
| TRIG | D5 |
| ECHO | D6 through voltage divider |

**ECHO Voltage Divider:**
- HC-SR04 ECHO → 1kΩ resistor → D6 input node
- D6 input node → 2kΩ resistor → GND

**Safety:** The HC-SR04 ECHO output is 5V. Use a voltage divider or logic-level shifter before connecting it to the ESP8266 GPIO. The standard HC-SR04 is not waterproof; protect it from splashes.

## Working Principle

1. The HC-SR04 sends ultrasonic pulses toward the water surface.
2. The sensor receives the reflected signal.
3. The ESP8266 calculates the distance.
4. The water level percentage is calculated using the tank's internal height.
5. The tank status is classified as LOW, MEDIUM, or HIGH.
6. The sensor values are sent to KiwisIoT through Wi-Fi.

### Water Level Calculation

Water Height = Tank Height − Distance

Water Level (%) = (Water Height / Tank Height) × 100

## KiwisIoT Dashboard Configuration

Create a dashboard on KiwisIoT and configure the following channels:

| Channel ID | Parameter | Unit |
|---|---|---|
| 0 | Distance | cm |
| 1 | Water Level | % |
| 2 | Tank Status | 0 = LOW, 1 = MEDIUM, 2 = HIGH |

The channel IDs configured in the dashboard must match the channel IDs used in the program.


## Configuration

Before uploading the program, update:


Set `TANK_HEIGHT` to the actual internal height of your tank in centimetres.

Install the ESP8266 board package and KiwisIoT Arduino library in Arduino IDE. Select NodeMCU 1.0 (ESP-12E Module), choose the correct COM port, and upload the program.

**Security:** Do not upload your actual Wi-Fi password or private credentials to a public repository.

## Applications

- Hostel water tank monitoring
- College and school water management
- Apartment water tank monitoring
- Residential water storage systems
- Smart building applications

## Future Improvements

- Automatic water pump control
- Low-water notifications
- High-water alerts
- Multiple tank monitoring
- Water usage analytics

## Project Links

**KiwisIoT Platform:** https://www.kiwisiot.com/](https://www.hackster.io/prakatheesh2105/iot-base-hostel-waterlevel-monitoring-use-esp8266-kiwisiot-774bf9)

**Learn More:** https://kiwisiot.in/

**GitHub Repository:** https://github.com/Kiwistron/KiwisIoT-Projects

**KiwisIoT Arduino Library:** https://github.com/Kiwistron/KiwisIoT
