# Hi, I'm Shailen

I'm an Engineering Systems and Computing student at the **University of Guelph** (B.Eng., expected April 2029), interested in hardware and embedded systems.

## What I'm working on

* Designing digital hardware in **VHDL** and running it on an **FPGA** (Xilinx Nexys 3)
* Writing real-time firmware on the **ESP32-S3** with ESP-IDF and FreeRTOS
* Building hands-on projects and getting comfortable with Git and GitHub workflows
* Modeling parts in **SolidWorks** (Certified SOLIDWORKS Associate, CSWA) to prototype my designs
* Looking for hardware and embedded systems co-op and internship opportunities


## Projects

* **[ESP32-S3 Dual-Core Velocity Controller (ESP-IDF, FreeRTOS)](https://github.com/ShailenN1/ESP32-S3-Dual-Core-Closed-Loop-Motor-Telemetry-Node)** – Wrote dual-core FreeRTOS firmware for a 100 Hz PI velocity controller on the ESP32-S3, with the control loop on Core 1 and setpoint polling and serial telemetry on Core 0. Uses the hardware quadrature counter, 20 kHz PWM, and ADC, with a software motor model in Wokwi simulation (0.12 s rise time, about 8% overshoot, and zero steady-state error on a full-scale step) and a fault input that zeroes the output and restarts cleanly
* **[Pedestrian Crossing Controller (VHDL, FPGA)](https://github.com/ShailenN1/Finite-State-Machines-A-pedestrian-crossing-controller)** – Implemented a four-state Moore finite state machine in VHDL for a road and pedestrian crossing on a Xilinx Nexys 3 board, in a team of four. Added a custom clock divider and seven-segment state display, integrated structurally in a top-level wrapper
* **[Dual-Sensor Hysteresis Temperature Controller (Arduino, C++)](https://github.com/ShailenN1/REPO-NAME-HERE)** – Built an Arduino Uno temperature controller in Wokwi that reads an EMA-filtered NTC thermistor and a DS18B20 over 1-Wire, and switches a relay with ±0.5 °C hysteresis around a 30 °C setpoint. Uses non-blocking `millis()` sampling and streams timestamped CSV telemetry
* **[Closed-Loop DC Motor Speed Regulator (Arduino, C++)](https://github.com/ShailenN1/Closed-Loop-DC-Motor-Speed-Regulator)** – Built an interrupt-driven PI speed controller with anti-windup for an Arduino Uno, simulated in Tinkercad Circuits. Encoder feedback and an L293D H-bridge hold the motor at a potentiometer-set target RPM
* **[UofG Management System (Java, JavaFX)](https://github.com/ShailenN1/UofG-Management-System)** – Built a JavaFX app with separate student and administrator dashboards in a team of 6, using GitHub forks, pull requests, and merges. I built the course dashboard (including add, edit, and delete) and the student and admin enrollment screens


## Skills

* **CAD:** Inventor, AutoCAD, SolidWorks
* **Languages:** Java (JavaFX), C#, C, C++, VHDL, Python
* **Tools:** Git/GitHub, IntelliJ IDEA, VS Code, Wokwi, MATLAB, Excel
* **Digital Design:** Finite State Machines, FPGA (Xilinx Nexys 3)
* **Embedded:** ESP32-S3 (ESP-IDF, FreeRTOS), Arduino (ATmega328P), Interrupts, PWM, ADC, 1-Wire, PI/PID and Hysteresis Control
* **Fabrication:** 3D Printing (PLA, ABS), Prototyping, Caliper Measurement


## Get in touch

* LinkedIn: [linkedin.com/in/shailen-naik-844098437](https://www.linkedin.com/in/shailen-naik-844098437/)
* Email: shailen@uoguelph.ca
