# Automated Railway Gate System

An IoT-based automated railway gate control system designed to improve safety at unmanned railway crossings by detecting approaching trains and controlling gate operations using an ESP32 and connected sensors.

## Project Overview

The system uses vibration and IR sensors to detect train movement and automate railway gate operations. An ESP32 processes sensor readings, activates an audible warning, and controls a servo motor to close and reopen the gate.

Cloud connectivity enables remote event monitoring and logging through AWS services.

## Technologies Used

- **Microcontroller:** ESP32
- **Sensors:** Vibration Sensor, IR Sensor
- **Actuator:** Servo Motor
- **Programming Language:** C++ (Arduino)
- **Connectivity:** Wi-Fi, HTTP
- **Cloud Services:** AWS IoT Core, Amazon DynamoDB, Amazon SNS
- **Time Synchronization:** NTP

## Hardware Components

| Component | Purpose |
----------------------------
| ESP32 | Processes sensor data and controls the system |
| Vibration Sensor | Detects vibrations associated with an approaching train |
| IR Sensor | Detects train presence and clearance |
| Servo Motor | Controls railway gate movement |
| Buzzer | Provides an audible warning before gate closure |

## System Architecture

1. The vibration sensor continuously monitors vibrations.
2. The ESP32 analyzes sensor readings using threshold-based detection and spike counting.
3. When train activity is detected, the buzzer is activated.
4. After the warning period, the servo motor closes the railway gate.
5. The IR sensor monitors train passage.
6. Once the train clears the crossing, the ESP32 reopens the gate.
7. Event details, including train arrival and gate status changes, are sent to the cloud backend through an HTTP API.
8. AWS services support event storage and notification workflows.

## Gate Control Logic

The system uses a four-state finite state machine:

| State | Description |
|---|---|
| WAITING_FOR_TRAIN | Monitors vibration sensor readings |
| BUZZER_ACTIVE | Activates the warning alarm |
| GATE_CLOSED | Keeps the gate closed while monitoring train passage |
| WAITING_FOR_NO_TRAIN | Waits for the train to clear before reopening the gate |


## Event Monitoring

The system generates event logs for:

- Train arrival detection
- Gate closure
- Train clearance
- Gate reopening

Timestamps are synchronized using an NTP server and included in the event payloads sent to the backend.

## Future Enhancements

- Improved sensor validation and redundant train detection.
- Offline event buffering during network interruptions.
- Enhanced cloud-based monitoring dashboard.
- Real-time system health monitoring.
- Additional fault detection and safety mechanisms.

