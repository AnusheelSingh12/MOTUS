MOTUS
Distributed Embedded Systems Platform
Intelligence Through Integration.

A modular embedded systems platform for real-time motor control, distributed electronic control units (ECUs), multi-node communication, edge computing, and intelligent telemetry.
1. Project Overview
MOTUS is an experimental, automotive-inspired embedded systems platform designed to investigate how multiple embedded controllers can cooperate as a distributed system.

The initial implementation is a low-voltage, dual-motor testbench. It brings together dedicated microcontroller-based ECUs, encoder feedback, motor-control hardware, a CAN network, a Raspberry Pi edge-computing platform, and a MATLAB-based telemetry workstation.

The project focuses on the complete engineering workflow: acquiring physical signals, making real-time control decisions, exchanging data between independent nodes, processing telemetry, and validating system behaviour through experiments.

MOTUS is being developed incrementally. Component choices, electrical ratings, pin assignments, and interfaces will be treated as provisional until verified against datasheets, board schematics, and prototype tests.
2. Project Objectives
- Develop a modular, distributed ECU architecture.
- Acquire and validate driver-interface inputs.
- Implement real-time, encoder-based dual-motor speed control.
- Establish communication between controllers using UART and CAN.
- Develop a dedicated sensor acquisition ECU.
- Acquire, timestamp, process, and log system telemetry.
- Measure electrical voltage, current, power, and energy.
- Deploy machine-learning inference on an edge-computing platform.
- Build a MATLAB application for live telemetry and engineering analysis.
- Validate the system through physical experiments, fault testing, and simulation.
3. System Architecture
MOTUS assigns dedicated responsibilities to independent processing units.
3.1 ESP32-S3 — Driver Interface ECU
Planned responsibilities:
- Acquire two accelerator-position signals (APPS1 and APPS2).
- Acquire the brake-position signal.
- Perform driver-input plausibility checks.
- Read Eco/Sport and Manual/Simulation selections.
- Handle the Ready-to-Drive (R2D) request.
- Provide local driver feedback through a display and indicators.
- Exchange driver-input information with the main VCU over UART.
The ESP32-S3 does not directly control the motors. It sends input information and requests to the STM32, which independently validates operating conditions.
3.2 STM32 NUCLEO-F446RE — Main VCU
The STM32 is the primary real-time controller.

Planned responsibilities:
- Receive and validate driver commands.
- Acquire quadrature encoder feedback from both motors.
- Calculate motor speed.
- Implement two independent PI speed-control loops.
- Generate motor PWM and direction signals.
- Interface with the motor driver.
- Manage operating states, enable conditions, and fault handling.
- Exchange telemetry and status information over CAN.
The STM32 must retain local control authority. The Raspberry Pi, MATLAB workstation, Wi-Fi connection, and machine-learning inference must not be prerequisites for basic motor control.
3.3 Sensor ECU — Distributed Sensor Acquisition
A dedicated microcontroller-based sensor node is planned.

Candidate sensors include:
- GPS receiver.
- IMU.
- Temperature sensors.
- Pressure sensors.
- Voltage and current measurement interfaces.
The sensor ECU will publish selected measurements over CAN. Its microcontroller and final sensor configuration remain to be evaluated.
3.4 Raspberry Pi 5 — Edge Computing and Telemetry Processing
The Raspberry Pi 5 is the central data-processing and edge-computing platform.

Planned responsibilities:
- Acquire and decode CAN messages.
- Timestamp and synchronize incoming data.
- Filter and preprocess telemetry.
- Calculate electrical power and energy.
- Run deployed machine-learning inference.
- Perform telemetry-based anomaly detection.
- Log raw and processed data.
- Publish processed telemetry and inference results to MATLAB.
The Raspberry Pi does not host the primary live dashboard and does not control the motors.
3.5 MATLAB Workstation — Telemetry and Engineering Analysis
A Windows engineering workstation running MATLAB will provide the primary user-facing telemetry application.

Planned responsibilities:
- Live telemetry visualization using App Designer.
- Motor RPM and setpoint monitoring.
- Driver-input and operating-state visualization.
- Voltage, current, power, and energy display.
- Fault and anomaly visualization.
- Session recording, import, and replay.
- Offline engineering analysis.
- Simulink-based motor and controller modelling.
- Machine-learning model development and training.
The Raspberry Pi performs live processing and inference; MATLAB provides visualization, analysis, and model development.
4. Communication Architecture
The planned communication links are:
Link	Interface	Purpose
ESP32-S3 ↔ STM32	UART	Driver inputs and VCU communication
STM32 ↔ Raspberry Pi	CAN	VCU telemetry and status
Sensor ECU ↔ CAN network	CAN	Sensor data transmission
Raspberry Pi ↔ MATLAB workstation	Ethernet / Wi-Fi	Processed telemetry and session data
Communication specifications—including message identifiers, signal definitions, units, update rates, timeouts, and error handling—will be documented in an Interface Control Document (ICD).
5. Hardware Scope
The initial prototype is a low-voltage dual-motor testbench.
Component	Intended role
ESP32-S3 development board	Driver Interface ECU
STM32 NUCLEO-F446RE	Main VCU
Raspberry Pi 5	Edge-computing platform
Sensor MCU	Sensor acquisition ECU
Two N20 geared DC motors	Motor-control testbench
Quadrature encoders	Motor speed feedback
Dual motor driver	Motor actuation
CAN transceivers	CAN physical-layer interface
TFT display and input devices	Driver interface
Custom PCBs	Main control, sensor, and power distribution
Hardware selections are not all frozen. Motor-driver suitability, power-supply capacity, protection, connector ratings, transceiver variants, and signal compatibility must be verified before fabrication.
Planned Custom PCBs
PCB-1: Main Control Board
- Interfaces for the ESP32-S3 and STM32 development boards.
- Driver-input connectors.
- Display and user-interface connections.
- UART interface between the driver ECU and VCU.
- Motor-control and encoder signal interfaces.
PCB-2: Sensor Board
- Dedicated sensor microcontroller.
- Sensor interfaces and signal conditioning.
- CAN transceiver and network connection.
- Modular sensor connectors.
PCB-3: Power Distribution Board
- Input protection and power switching.
- Fused power distribution.
- Regulated logic supply rails.
- Separate motor and logic power branches.
- Test points and expansion provisions.
6. Software Architecture
Platform	Planned environment	Main software
ESP32-S3	ESP-IDF / Arduino framework	Driver interface firmware
STM32	STM32CubeIDE	VCU and motor-control firmware
Sensor MCU	To be selected	Sensor acquisition firmware
Raspberry Pi 5	Linux / Python	CAN processing, logging, edge inference
Workstation	MATLAB / Simulink	App Designer, modelling, analysis, ML training
Edge AI and Anomaly Detection
Machine-learning models will initially be developed and evaluated on the workstation, then deployed to the Raspberry Pi for inference.

Potential input features include:
- Target and measured motor speed.
- Motor speed error.
- Motor current.
- Motor temperature.
- Electrical power consumption.
- Acceleration and deceleration behaviour.
The initial ML output will be advisory diagnostic information. It will not directly override the real-time motor controller or safety-related decisions.
7. Development Roadmap
Phase	Milestone
01	Define system requirements and architecture
02	Evaluate components and electrical ratings
03	Prepare pin assignments and Interface Control Document
04	Bring up each MCU and develop initial firmware
05	Validate UART and CAN communication
06	Implement encoder feedback and dual-motor control
07	Design, fabricate, and validate custom PCBs
08	Integrate the sensor ECU
09	Develop Raspberry Pi telemetry acquisition and processing
10	Develop the MATLAB telemetry application
11	Validate controllers using Simulink and experiments
12	Train, deploy, and evaluate edge-ML models
13	Complete system integration and fault testing
Each milestone will be documented with design decisions, implementation details, test procedures, results, and engineering observations.
8. Engineering Principles
1. Modularity: Each ECU has a defined responsibility and interface.
2. Separation of concerns: Real-time control, telemetry processing, and visualization remain independent.
3. Local control authority: The main VCU does not depend on the Pi or workstation for basic motor operation.
4. Measurement-driven development: Performance claims are supported by measured results.
5. Documented interfaces: Pin assignments, connectors, power rails, and protocols are recorded.
6. Incremental validation: Subsystems are tested before full system integration.
7. Traceable decisions: Provisional choices and design revisions are documented.
9. Project Scope and Limitations
MOTUS is an experimental, low-voltage embedded systems testbench inspired by distributed automotive electronics.

It is intended for academic development, prototyping, and engineering experimentation. It is not a production vehicle controller, a traction EV system, or a safety-certified automotive platform.
10. Current Project Status
- Stage: Initial project setup and system definition
- Architecture: Initial distributed architecture defined
- Hardware: Component evaluation and electrical design in progress
- Firmware: Not yet integrated
- PCBs: Planned; pin assignments and electrical interfaces require validation
- Telemetry and edge AI: Planned
11. Repository Structure
The repository will grow alongside implementation. The intended structure is:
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
Directories will be added as their corresponding work begins; this structure is a guide, not a claim that every subsystem already exists.
MOTUS — Intelligence Through Integration.
