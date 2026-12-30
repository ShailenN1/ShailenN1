# Hi, I'm Shailen

I'm an Engineering Systems and Computing student at the **University of Guelph** (B.Eng., expected April 2029), interested in hardware and embedded systems.

## What I'm working on

- Designing digital hardware in **VHDL** and running it on an **FPGA** (Xilinx Nexys 3)
- Building hands-on projects and getting comfortable with Git and GitHub workflows
- Modeling parts in **SolidWorks** (Certified SOLIDWORKS Associate, CSWA) to prototype my designs
- Looking for hardware and embedded systems co-op and internship opportunities

## Projects

- **[ESP32-S3 Dual-Core Closed-Loop Motor & Telemetry Node (ESP-IDF, FreeRTOS, C)](https://github.com/ShailenN1/ESP32-S3-Dual-Core-Closed-Loop-Motor-Telemetry-Node)** – Built a deterministic dual-core motor velocity controller and telemetry node on the ESP32-S3 using native ESP-IDF v5.5.7 and FreeRTOS, simulated in VS Code with Wokwi. Core 1 runs a 100 Hz PID control loop using hardware PCNT 4x quadrature decoding, 20 kHz MCPWM output, integral anti-windup, duty-cycle clamping, and an active-LOW fault override. Core 0 polls the ADC setpoint and streams 10 Hz CSV telemetry via lock-free IPC (Queue + RingBuffer) for Python (`pandas`/`matplotlib`) plotting
- **[Pedestrian Crossing Controller (VHDL, FPGA)](https://github.com/ShailenN1/Finite-State-Machines-A-pedestrian-crossing-controller)** – Designed a Moore finite state machine in VHDL for a road and pedestrian crossing on a Xilinx Nexys 3 board. A pedestrian request switch steps the lights through four states (road green, road amber, walk on, walk clear), with a custom clock divider slowing transitions to a visible rate and the current state shown on the seven-segment display. Modules are integrated structurally in a top-level wrapper
- **[Closed-Loop DC Motor Speed Regulator (Arduino, C++)](https://github.com/ShailenN1/Closed-Loop-DC-Motor-Speed-Regulator)** – Built an interrupt-driven PI speed controller for an Arduino Uno (ATmega328P), simulated in Tinkercad Circuits. Encoder pulses are counted on a hardware interrupt, speed is computed at a fixed 10 Hz sample rate, and an L293D H-bridge driven by PWM holds the motor at a target RPM set by a potentiometer. Includes integral anti-windup and live serial telemetry for plotting
- **[12-in-1 Solar + Hydraulic Kit Reverse Engineering](https://github.com/ShailenN1/12-in-1-reverse-engineering-project)** – Measured components with calipers, modeled them in SolidWorks, and produced 2D drawings and an assembly animation in a team of 6
- **[UofG Management System (Java, JavaFX)](https://github.com/ShailenN1/UofG-Management-System)** – Built a JavaFX app with separate student and administrator dashboards in a team of 6, using GitHub forks, pull requests, and merges. I built the course dashboard (including add, edit, and delete) and the student and admin enrollment screens

## Skills

- **CAD:** Inventor, AutoCAD, SolidWorks
- **Languages:** C, Python, Java, C#, VHDL
- **Tools:** Git/GitHub, IntelliJ IDEA, VS Code, Wokwi, JavaFX, MATLAB, Excel
- **Digital Design:** VHDL, Finite State Machines, FPGA (Xilinx Nexys 3)
- **Embedded:** ESP32-S3 (ESP-IDF, FreeRTOS, MCPWM, PCNT), Arduino (ATmega328P), Interrupts, PWM, PID/PI Control
- **Fabrication:** 3D Printing (PLA, ABS), Prototyping, Caliper Measurement

## Get in touch

- LinkedIn: [linkedin.com/in/shailen-naik-844098437](https://www.linkedin.com/in/shailen-naik-844098437/)
- Email: shailen@uoguelph.ca
