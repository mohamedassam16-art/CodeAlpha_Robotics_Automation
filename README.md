# CodeAlpha Robotics & Automation Internship Portfolio

> Deliverables from the CodeAlpha Virtual Robotics & Automation Internship: a research report, an automation system design and an IoT mini-project proposal.

![Internship](https://img.shields.io/badge/CodeAlpha-Robotics%20%26%20Automation-blue)
![Tasks](https://img.shields.io/badge/tasks%20delivered-3%20of%204-success)
![Period](https://img.shields.io/badge/20%20Nov%20to%2020%20Dec%202026-informational)

| | |
|---|---|
| **Intern** | Mohamed Essam Refaat |
| **Intern ID** | CA/DF1/440462 |
| **Program** | CodeAlpha Virtual Robotics & Automation Internship (online) |
| **Duration** | 20 November 2026 to 20 December 2026 |
| **Requirement** | Complete 2 or 3 of the 4 listed tasks |

---

## Task Overview

| Task | Title | Status | Deliverables |
|------|-------|--------|--------------|
| 1 | Research report on robotics applications | Delivered | [Folder](Task1_Research_Report/) · PDF report · video |
| 2 | Robotic arm simulation | Not part of this submission | n/a |
| 3 | Automation system design | Delivered | [Folder](Task3_Automation_System_Design/) · blueprint · design report · video |
| 4 | Mini project: IoT in robotics and automation | Delivered | [Folder](Task4_Mini_Project/) · proposal PDF · README with diagrams |

---

## Task 1: Robotics Applications in Autonomous Vehicles and Drones

A 9-page report (about 1,650 words, 7 figures, 14 references) on perception, sensor fusion, planning and control, with real deployment data through November 2026 (Waymo, drone delivery, FAA Part 108).

![Sense-plan-act loop](Task1_Research_Report/images/fig2_sense_plan_act.png)

- **Highlights:** SLAM, EKF/UKF fusion, A*/RRT*/MPC planning, cascaded drone control, SAE J3016 levels
- **Read more:** [Task 1 README](Task1_Research_Report/README.md) · [PDF](Task1_Research_Report/docs/Task1_Research_Report.pdf)

---

## Task 3: Industrial Automated Conveyor Belt Sorting System

An ATmega32 design that detects, measures and classifies packages (height and metal/non-metal) and routes them to Bin A, Bin B or Reject with a servo diverter, protected by a hardware emergency stop.

![Task 3 blueprint](Task3_Automation_System_Design/images/blueprint_full.png)

- **Highlights:** multi-sensor control, decision matrix, state machine, pin mapping, opto-isolation and flyback protection
- **Read more:** [Task 3 README](Task3_Automation_System_Design/README.md) · [Blueprint](Task3_Automation_System_Design/docs/Task3_Blueprint.pdf) · [Report](Task3_Automation_System_Design/docs/Task3_Design_Report.pdf)

---

## Task 4: Smart IoT-Enabled Automated Warehouse & Conveyor Monitoring

A technical proposal that adds an ESP32-S3 edge gateway, MQTT telemetry, a Node-RED dashboard and condition-based fault alerts to the Task 3 sorter, while keeping real-time sorting and the E-Stop on the ATmega32.

![Task 4 architecture](Task4_Mini_Project/images/fig1_architecture.png)

- **Highlights:** four-layer IIoT architecture, MQTT topics and QoS design, alert rules, 4-week validation plan
- **Read more:** [Task 4 README](Task4_Mini_Project/README.md) · [Proposal PDF](Task4_Mini_Project/docs/Task4_Mini_Project_Proposal.pdf)

> Tasks 3 and 4 form one story: Task 3 is the deterministic sorting controller, and Task 4 is the IoT layer built on top of it.

---

## Skills Demonstrated

| Area | Evidence |
|------|----------|
| Embedded systems | ATmega32 timers, PWM, interrupts, UART, pin planning (Tasks 3, 4) |
| Sensors and actuators | IR, ultrasonic, inductive, current and temperature sensing; L298N, servo (Tasks 3, 4) |
| Control and state machines | Decision matrix, state diagram, PID and cascaded control concepts (Tasks 1, 3) |
| Industrial IoT | ESP32, MQTT QoS design, TLS, Node-RED, InfluxDB (Task 4) |
| Robotics theory | Sensor fusion, SLAM, motion planning (Task 1) |
| Safety engineering | Hardware E-Stop, isolation, flyback protection, fault alerts (Tasks 3, 4) |
| Technical writing | Research report with references, design report, proposal, README documentation |

## Tools and Technologies

| Category | Items |
|----------|-------|
| Microcontrollers | ATmega32, ESP32-S3 |
| Drivers and sensors | L298N, MG996R/SG90 servo, HC-SR04, inductive sensor, IR, ACS712, DS18B20 |
| Protocols | UART, PWM, MQTT over TLS 1.2 |
| Software stack | Mosquitto, Node-RED, InfluxDB |
| Standards | SAE J3016 |

## Repository Structure

```text
CodeAlpha_Robotics_Automation_Internship/
├── README.md
├── Task1_Research_Report/
│   ├── README.md
│   ├── docs/          # report PDF
│   ├── images/        # figures
│   └── video/         # walkthrough slideshow
├── Task3_Automation_System_Design/
│   ├── README.md
│   ├── docs/          # blueprint and design report PDFs
│   ├── images/        # blueprint and diagram crops
│   └── video/         # walkthrough slideshow
└── Task4_Mini_Project/
    ├── README.md
    ├── docs/          # proposal PDF
    └── images/        # architecture, power, pipeline, alert and dashboard diagrams
```

## Notes

- Tasks 3 and 4 are design and proposal documents. No built hardware or measured results are claimed; performance numbers in Task 4 are design targets.
- Task 1 figures about deployments are dated November 2026 and, where noted, come from companies themselves.
- Videos are silent slideshows; add narration before publishing.

## Contact

**Mohamed Essam Refaat**

- LinkedIn: `<add your LinkedIn profile link>`
- GitHub: `<add your GitHub profile link>`
- Email: `<add your email>`

*Prepared for the CodeAlpha Robotics & Automation Internship, November 2026.*
