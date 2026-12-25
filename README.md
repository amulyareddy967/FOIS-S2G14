# FOIS-S2G14
# FleetMile – Automated Odometer and Preventive Maintenance Tracker

## 1. Project Description

FleetMile is an IoT-based automated odometer and preventive maintenance tracking system designed to monitor vehicle distance and provide timely maintenance reminders.

The system uses an ESP32 and Hall Effect Sensor to detect wheel rotations and calculate the distance travelled. The calculated distance is displayed on an LCD and transmitted through Wi-Fi to an IoT dashboard. The system also provides maintenance alerts when servicing is due.

## 2. Objectives

- Automatically measure the distance travelled by a vehicle.
- Detect wheel rotations using a Hall Effect Sensor.
- Calculate distance using an ESP32.
- Display distance information on an LCD.
- Send vehicle data to an IoT dashboard using Wi-Fi.
- Provide preventive maintenance reminders.

## 3. Team Members

| S.No. | Name | Roll Number |
|---|---|---|
| 1 | Amulya | 2620030210 |
| 2 | Akshaya | 2620030209 |
| 3 | Vaishnavi | 2620030208 |
| 4 | Harshitha | 2620030451 |

## 4. Hardware Components Used

| S.No. | Component | Function |
|---|---|---|
| 1 | ESP32 | Processes sensor data and provides Wi-Fi connectivity |
| 2 | Hall Effect Sensor (A3144) | Detects wheel rotations |
| 3 | Magnet | Helps the sensor detect wheel movement |
| 4 | DC Geared Motor | Rotates the wheel |
| 5 | Wheel | Represents vehicle wheel movement |
| 6 | LCD Display | Displays distance travelled |
| 7 | Buzzer | Provides maintenance alerts |
| 8 | Connecting Wires | Establish electrical connections |

## 5. Working Principle

1. A magnet is attached to the rotating wheel.
2. The Hall Effect Sensor detects the magnet whenever it passes the sensor.
3. The sensor sends signals to the ESP32.
4. The ESP32 counts the rotations and calculates the distance travelled.
5. The distance is displayed on the LCD.
6. The ESP32 transmits the collected data to an IoT dashboard through Wi-Fi.
7. Maintenance reminders are generated when the predefined service distance is reached.

## 6. Repository Structure

```text
FleetMile/
│
├── README.md
│
├── src/
│   ├── main.ino
│   └── sensor_code.ino
│
├── components/
│   └── hardware_components.md
│
├── diagrams/
│   ├── block_diagram.png
│   └── circuit_diagram.png
│
├── report/
│   └── FleetMile_Project_Report.pdf
│
└── prototype/
    ├── prototype_photo1.jpg
    ├── prototype_photo2.jpg
    └── demonstration_video_link.txt
```

## 7. Block Diagram

The overall working process of FleetMile:

**Wheel Rotation → Magnet → Hall Effect Sensor → ESP32 → LCD Display**

**ESP32 → Wi-Fi → IoT Dashboard → Maintenance Alerts**

Block diagram: `diagrams/block_diagram.png`

## 8. Circuit Diagram

The circuit diagram represents the connections between the ESP32, Hall Effect Sensor, LCD Display, buzzer and other hardware components.

Circuit diagram: `diagrams/circuit_diagram.png`

## 9. Software and Technologies Used

- Arduino IDE
- Embedded C/C++
- ESP32 Microcontroller
- Wi-Fi Communication
- Internet of Things (IoT)

## 10. Source Code

The complete source code with proper comments is available in the `src` folder.

## 11. Project Report

The complete project report is available in:

`report/FleetMile_Project_Report.pdf`

## 12. Working Prototype

Photographs of the developed hardware prototype are available in the `prototype` folder.

## 13. Demonstration Video

The demonstration video explains the working of the FleetMile project, including wheel rotation detection, distance calculation and maintenance alerts.

**Video Link:** [Insert Your Demonstration Video Link Here]

## 14. Expected Outcome

FleetMile provides an automated method of monitoring vehicle distance and tracking maintenance requirements. It reduces manual distance recording and helps users identify when vehicle servicing is due.

## 15. Conclusion

FleetMile demonstrates how IoT technology can be used for vehicle monitoring and preventive maintenance. By integrating an ESP32, Hall Effect Sensor, LCD and Wi-Fi communication, the system provides an automated approach to distance measurement and maintenance tracking.

---

**Project Name:** FleetMile  
**Domain:** Internet of Things (IoT)  
**Project Type:** Hardware and Software Based IoT Project  
**Institution:** KL University
