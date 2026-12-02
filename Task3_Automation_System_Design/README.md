# Task 3: Industrial Automated Conveyor Belt Sorting System

> An ATmega32-based design that detects packages on a conveyor, classifies each by height and material, and routes it to the correct bin with a servo diverter, with a hardware emergency stop on a dedicated interrupt.

![Task](https://img.shields.io/badge/CodeAlpha-Task%203-blue)
![MCU](https://img.shields.io/badge/MCU-ATmega32%20%40%2016%20MHz-informational)
![Status](https://img.shields.io/badge/status-design%20stage-orange)

| | |
|---|---|
| **Author** | Mohamed Essam Refaat (CA/DF1/440462) |
| **Drawing no.** | CA-T3-SYS-01, Rev A (A3 landscape blueprint) |
| **Blueprint** | [`docs/Task3_Blueprint.pdf`](docs/Task3_Blueprint.pdf) / [`images/blueprint_full.png`](images/blueprint_full.png) |
| **Design report (3 pages)** | [`docs/Task3_Design_Report.pdf`](docs/Task3_Design_Report.pdf) |
| **Video walkthrough** | [`video/CodeAlpha_Task3_Video.mp4`](video/CodeAlpha_Task3_Video.mp4) (silent slideshow, add narration before posting) |
| **Date** | 22 November 2026 |

> **Note:** this is a design deliverable (blueprint and report). No hardware build or measured results are claimed.

![Full blueprint](images/blueprint_full.png)

## How It Works

| Step | What happens |
|------|--------------|
| 1. Detect | IR sensor S1 sees a package at the entry and the ATmega32 starts the belt (75% PWM through the L298N) |
| 2. Measure | HC-SR04 ultrasonic sensor S2 measures package height against a 15 cm limit |
| 3. Check material | Inductive sensor S3 reports metal or non-metal |
| 4. Classify and sort | The servo diverter moves to 45° (Bin A), 0° (Bin B) or 90° (Reject) |
| 5. Update | LCD shows status and batch counters; the loop returns to polling |
| Idle | After 5 s without an object the belt stops and the LCD shows READY |

## System Specifications

| Parameter | Value |
|-----------|-------|
| Controller | ATmega32 @ 16 MHz, 8-bit AVR RISC, 5V logic |
| Power | 12V DC motor rail, 5V logic rail from LM7805 |
| Belt drive | PWM via L298N (Timer0 Fast PWM), 75% duty while running |
| Diverter | Servo (SG90/MG996R) at 0°, 45°, 90° (Timer1, 50 Hz) |
| Display | 16×2 LCD, 4-bit mode |
| Height limit | 15 cm (standard vs. oversized) |

## Hardware Architecture

![Hardware architecture block diagram](images/block_diagram.png)

| Component | Interface / pin | Role |
|-----------|-----------------|------|
| ATmega32 MCU | 16 MHz, 5V logic | Real-time controller: sensor polling, sorting logic, PWM generation |
| IR entry sensor (S1) | PA0, digital in (LM358 comparator conditioning) | Package arrival, starts the belt |
| HC-SR04 ultrasonic (S2) | TRIG PA1, ECHO PA2 | Height measurement |
| Inductive sensor (S3) | PA3, via PC817 opto-isolation | Metal vs. non-metal |
| L298N + DC motor | IN1/IN2 PB0-PB1, ENA PB3 (OC0) | 12V belt drive with PWM speed control, flyback diodes |
| Servo diverter | OC1A PD5, 50 Hz | Routes items to Bin B, Bin A or Reject |
| 16×2 LCD | PC0-PC5 | Status, classification, batch counters |
| Buzzer + status LEDs | PB6, PB4 (green), PB5 (red) | Fault alarm and run/fault indication |
| E-Stop + Start | INT0 PD2, START PD3 | Latching emergency stop and start button with debounce |

## Control Flowchart

![Control flowchart](images/flowchart.png)

## Decision Matrix

| Height (S2) | Material (S3) | Servo | Action |
|-------------|---------------|-------|--------|
| ≤ 15 cm | Metal | 45° | Bin A (accept) |
| ≤ 15 cm | Non-metal | 0° | Bin B (accept) |
| > 15 cm | Any | 90° | Reject (alarm) |

## System States

![State diagram](images/state_diagram.png)

| State | IR S1 | Height (S2) | Metal (S3) | Behaviour |
|-------|-------|-------------|------------|-----------|
| S0 Idle | 0 | n/a | n/a | Belt stopped after 5 s timeout; LCD shows READY |
| S1 Metal | 1 | ≤ 15 cm | Metal | Belt at 75% PWM; servo to 45°; routed to Bin A |
| S2 Standard | 1 | ≤ 15 cm | Non-metal | Belt at 75% PWM; servo holds 0°; routed to Bin B |
| S3 Reject | 1 | > 15 cm | Any | Buzzer alert; servo to 90°; oversized item to Reject bin |
| S4 E-Stop | Any | n/a | n/a | Hardware interrupt halts the L298N; manual reset required |

## Pin Mapping (ATmega32)

| Pin | Signal | I/O | Pin | Signal | I/O |
|-----|--------|-----|-----|--------|-----|
| PA0 | S1 IR entry | IN | PB5 | Red LED (fault) | OUT |
| PA1 | HC-SR04 TRIG | OUT | PB6 | Buzzer | OUT |
| PA2 | HC-SR04 ECHO | IN | PC0-PC3 | LCD D4-D7 | OUT |
| PA3 | S3 material | IN | PC4 | LCD RS | OUT |
| PB0 | L298N IN1 | OUT | PC5 | LCD E | OUT |
| PB1 | L298N IN2 | OUT | PD2 | E-Stop (INT0) | IRQ |
| PB3 | L298N ENA (OC0) | PWM | PD3 | START button | IN |
| PB4 | Green LED (run) | OUT | PD5 | Servo (OC1A) | PWM |

## Physical Layout

![Physical conveyor layout](images/physical_layout.png)

*Not to scale. The package travels from the entry through S1, S2 (inspection bridge) and S3, then reaches the diverter gate.*

## Safety and Protection

| Feature | Description |
|---------|-------------|
| Emergency stop | Latching button on INT0 (PD2), highest-priority interrupt, active in every state |
| Motor shutdown | PWM duty forced to 0 and IN1/IN2 driven low; belt halts at once |
| Fault alarm | Buzzer (PB6) and red LED (PB5) on E-Stop or a rejected item |
| Manual reset | Operator clears the E-Stop, then presses START (PD3) |
| Opto-isolation | PC817 isolates the 12V inductive sensor output from the 5V input |
| Flyback diodes | Absorb back-EMF from the conveyor motor on the L298N outputs |
| Signal conditioning | LM358 comparators clean up the IR sensor output |

## Scalability

The report notes a path to PLC control or IoT telemetry over UART/Modbus for OEE monitoring. This is developed in [Task 4](../Task4_Mini_Project/), which adds an ESP32-S3 gateway and MQTT on top of this design.

## Author

**Mohamed Essam Refaat** | CodeAlpha Robotics & Automation Intern | ID: CA/DF1/440462
