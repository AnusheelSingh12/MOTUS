# MOTUS
### Modular Onboard Telemetry and Unified Systems

**A distributed embedded platform for real-time motor control, vehicle telemetry, edge computing and intelligent system analysis.**

> MOTUS is an experimental automotive-inspired embedded systems platform designed to explore distributed electronic control units, real-time motor control, inter-controller communication, telemetry acquisition, edge computing and machine-learning-based anomaly detection.

---

## 1. Project Overview

MOTUS is a modular embedded systems testbench that integrates multiple microcontrollers, motor-control hardware, sensor interfaces and an edge-computing platform into a unified system.

The project aims to develop a distributed architecture in which individual electronic control units (ECUs) perform dedicated functions while communicating with one another through defined interfaces and communication protocols.

The platform will initially use a dual-motor testbench to investigate closed-loop motor control, distributed control architecture, sensor acquisition, power monitoring, telemetry processing and intelligent anomaly detection.

Rather than functioning as a standalone motor-control demonstration, MOTUS is intended to demonstrate the integration of hardware, firmware, communication networks, control algorithms and data-processing systems.

## 2. Project Objectives

The primary objectives are:

- Develop a modular, distributed ECU architecture.
- Implement independent driver-input acquisition and validation.
- Develop a real-time dual-motor control system.
- Implement encoder-based speed measurement and closed-loop PI control.
- Establish communication between controllers using UART and CAN.
- Develop a dedicated sensor acquisition ECU.
- Implement centralized telemetry acquisition and processing.
- Calculate electrical power and energy consumption.
- Deploy machine-learning inference on an edge-computing platform.
- Develop a MATLAB-based telemetry and engineering analysis application.
- Validate the system through physical experimentation and simulation.

## 3. System Architecture

MOTUS follows a distributed architecture with dedicated responsibilities assigned to individual processing units.

### 3.1 ESP32-S3 — Driver Interface ECU

Responsible for acquiring and validating driver-related inputs.

Planned functions:
- Accelerator position sensing (APPS1 and APPS2).
- Brake position sensing.
- APPS plausibility checks.
- Eco/Sport mode selection.
- Manual/Simulation mode selection.
- Ready-to-drive request.
- TFT display and driver feedback.
- UART communication with the main VCU.

The ESP32-S3 does not directly control the motors. It communicates driver requests and input information to the STM32.

### 3.2 STM32 NUCLEO-F446RE — Main VCU

The STM32 acts as the primary real-time controller.

Planned functions:
- Receive and validate driver commands.
- Acquire quadrature encoder feedback.
- Calculate motor speed.
- Implement two independent PI speed controllers.
- Generate motor PWM and direction signals.
- Interface with the motor driver.
- Manage operating states and fault conditions.
- Communicate with other ECUs through CAN.
- Maintain local control independently of the Raspberry Pi.

The STM32 retains authority over motor operation. Loss of the telemetry computer or external network must not compromise local motor-control safety.

### 3.3 Sensor ECU — Distributed Sensor Acquisition

A dedicated microcontroller-based sensor node will collect data from external sensors.

Candidate sensors include:
- GPS receiver.
- IMU.
- Temperature sensors.
- Pressure sensors.
- Voltage and current measurement interfaces.

The sensor ECU will communicate with the rest of the platform through CAN.

The exact microcontroller and sensor configuration will be finalized after component evaluation.

### 3.4 Raspberry Pi 5 — Edge Computing and Telemetry Processing

The Raspberry Pi 5 acts as the central data-processing and edge-computing platform.

Planned functions:
- CAN data acquisition.
- CAN message decoding.
- Timestamping and data synchronization.
- Telemetry filtering and preprocessing.
- Voltage, current, power and energy calculations.
- Data logging and session management.
- Machine-learning inference.
- Anomaly detection.
- Publishing processed telemetry to MATLAB.

The Raspberry Pi is not responsible for real-time motor control.

### 3.5 MATLAB Workstation — Telemetry and Engineering Analysis

A Windows-based engineering workstation running MATLAB will provide the primary user-facing telemetry application.

Planned functions:
- Live telemetry visualization using App Designer.
- Motor RPM and setpoint monitoring.
- Driver input visualization.
- Electrical power and energy analysis.
- Fault and anomaly visualization.
- Telemetry recording and session replay.
- Offline data analysis.
- Simulink-based motor and controller modelling.
- Machine-learning model development and training.

The Raspberry Pi performs live data processing and inference, while MATLAB provides visualization, analysis and model development.

---

## 4. Hardware Architecture

The initial prototype will be developed around a low-voltage dual-motor testbench.

| Component | Intended role |
|---|---|
| ESP32-S3 | Driver Interface ECU |
| STM32 NUCLEO-F446RE | Main VCU |
| Raspberry Pi 5 | Edge Computing Platform |
| Sensor MCU | Sensor Acquisition ECU |
| N20 Geared DC Motors × 2 | Motor-control testbench |
| Quadrature Encoders | Motor speed feedback |
| Dual Motor Driver | Motor actuation |
| CAN Transceivers | CAN physical-layer interface |
| TFT Display | Driver interface |
| Custom PCBs × 3 | Main Control, Sensor and Power Distribution |

*Component selection, electrical ratings and interface assignments are subject to datasheet verification and prototype testing.*

### Planned Custom PCBs

**PCB-1: Main Control Board**
- ESP32-S3 and STM32 integration.
- Driver input interfaces.
- TFT and user-interface connections.
- UART communication.
- Motor-control signal interfaces.

**PCB-2: Sensor Board**
- Dedicated sensor microcontroller.
- Sensor interfaces and conditioning.
- CAN communication.
- Modular sensor connections.

**PCB-3: Power Distribution Board**
- Input protection and power switching.
- Fused power distribution.
- Regulated 5 V and 3.3 V rails.
- Separate motor and logic power branches.
- Test points and expansion provisions.

---

## 5. Communication Architecture

The platform will use a combination of UART, CAN and Ethernet/Wi-Fi.

| Communication link | Protocol | Purpose |
|---|---|---|
| ESP32-S3 ↔ STM32 | UART | Driver input and VCU communication |
| STM32 ↔ Raspberry Pi | CAN | Vehicle telemetry and status |
| Sensor ECU ↔ Network | CAN | Sensor data transmission |
| Raspberry Pi ↔ MATLAB | Ethernet/Wi-Fi | Processed telemetry transfer |

The communication interfaces will be defined through documented message structures, signal definitions, units, update rates and error-handling mechanisms.

---

## 6. Software Architecture

| Platform | Development environment | Primary software |
|---|---|---|
| ESP32-S3 | ESP-IDF / Arduino framework | Driver interface firmware |
| STM32 | STM32CubeIDE | VCU and motor-control firmware |
| Sensor MCU | TBD | Sensor acquisition firmware |
| Raspberry Pi 5 | Python / Linux | CAN processing, logging and ML inference |
| Dell Workstation | MATLAB R2026a | App Designer, Simulink and ML training |

### Edge AI

Machine-learning models will initially be trained and evaluated on the workstation before deployment to the Raspberry Pi.

The intended application is telemetry-based anomaly detection using features such as:
- Motor speed and speed error.
- Motor current.
- Motor temperature.
- Electrical power consumption.
- Motor acceleration and deceleration behaviour.

ML outputs will initially serve as diagnostic information and will not directly override the real-time motor controller.

---

## 7. Development Roadmap

The project will follow an incremental development and validation approach.

| Phase | Development milestone |
|---|---|
| 01 | System requirements and architecture |
| 02 | Component selection and electrical design |
| 03 | Interface Control Document and pin allocation |
| 04 | Individual MCU bring-up and firmware |
| 05 | UART and CAN communication validation |
| 06 | Dual-motor control and encoder integration |
| 07 | Custom PCB design and fabrication |
| 08 | Sensor ECU development |
| 09 | Raspberry Pi telemetry acquisition and processing |
| 10 | MATLAB telemetry application |
| 11 | Simulink modelling and experimental validation |
| 12 | ML training, deployment and anomaly detection |
| 13 | System integration and fault testing |

Each phase will be documented with design decisions, implementation details, test results and engineering observations.

---

## 8. Engineering Principles

MOTUS will follow these development principles:

1. **Modularity:** Each ECU should have a clearly defined responsibility.
2. **Separation of concerns:** Real-time control, telemetry processing and visualization must remain independent.
3. **Fault tolerance:** Failure of the telemetry computer or external communication must not compromise local motor-control safety.
4. **Measurement-driven development:** Performance claims must be supported by experimental results.
5. **Documented interfaces:** Pin assignments, connectors, power rails and communication protocols must be recorded.
6. **Incremental validation:** Each subsystem must be tested before complete system integration.

---

## 9. Project Scope

MOTUS is an experimental low-voltage embedded systems testbench inspired by distributed automotive electronics.

It is intended for academic research, prototyping and engineering experimentation.

It is not a production vehicle controller, a traction EV system or a safety-certified automotive platform.

---

## 10. Project Status

**Status:** Initial architecture and planning

**Development stage:** System definition and component evaluation

**Target platform:** Dual-motor embedded control and telemetry testbench

**Documentation:** Under development

---

## 11. Repository Structure

The repository will progressively follow a structure similar to:

```text
MOTUS/
├── README.md
├── docs/
│   ├── system_architecture/
│   ├── electrical_design/
│   ├── interface_control/
│   ├── communication_protocols/
│   └── test_reports/
├── hardware/
│   ├── main_control_board/
│   ├── sensor_board/
│   └── power_distribution_board/
├── firmware/
│   ├── driver_interface_ecu/
│   ├── main_vcu/
│   └── sensor_ecu/
├── raspberry_pi/
│   ├── can_interface/
│   ├── telemetry_processing/
│   ├── data_logging/
│   └── edge_ai/
├── matlab/
│   ├── app_designer/
│   ├── simulink_models/
│   └── data_analysis/
├── datasets/
└── experiments/
```

---

**MOTUS — Engineering a distributed embedded platform, one subsystem at a time.**
