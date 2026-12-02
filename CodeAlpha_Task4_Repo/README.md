# Smart IoT-Enabled Automated Warehouse & Conveyor Monitoring System

> A dual-microcontroller IIoT retrofit that keeps conveyor sorting deterministic on an **ATmega32** and adds telemetry, remote supervision and condition-based fault alerts through an **ESP32-S3** and **MQTT**.

![Status](https://img.shields.io/badge/status-proposal%20%2F%20design%20stage-orange)
![Track](https://img.shields.io/badge/track-IoT%20in%20Robotics%20%26%20Automation-blue)
![MCU](https://img.shields.io/badge/MCU-ATmega32-informational)
![Gateway](https://img.shields.io/badge/gateway-ESP32--S3-informational)
![Protocol](https://img.shields.io/badge/protocol-MQTT%20over%20TLS%201.2-success)

**Task 4 deliverable (Mini Project Proposal)** for the CodeAlpha Virtual Robotics & Automation Internship.
Full proposal: [`docs/Task4_Mini_Project_Proposal.pdf`](docs/Task4_Mini_Project_Proposal.pdf)

| | |
|---|---|
| **Author** | Mohamed Essam Refaat |
| **Intern ID** | CA/DF1/440462 |
| **Internship** | CodeAlpha Robotics & Automation, 20 Nov 2026 to 20 Dec 2026 |
| **Track** | IoT in Robotics and Automation |
| **Submitted** | 22 November 2026 |

> **Note:** this repository documents a **technical proposal and design**. The prototype and firmware are planned work, and every performance figure below is a design target, not a measured result.

![System architecture](images/fig1_architecture.png)

---

## Table of Contents

1. [Problem and Solution](#1-problem-and-solution)
2. [Engineering Objectives](#2-engineering-objectives)
3. [System Architecture](#3-system-architecture)
4. [Components](#4-components)
5. [Power Distribution and Signal Isolation](#5-power-distribution-and-signal-isolation)
6. [Sorting Logic](#6-sorting-logic)
7. [Data Pipeline and MQTT Design](#7-data-pipeline-and-mqtt-design)
8. [Alerting](#8-alerting)
9. [Dashboard Concept](#9-dashboard-concept)
10. [Implementation Plan](#10-implementation-plan)
11. [Validation Tests](#11-validation-tests)
12. [Risks and Mitigations](#12-risks-and-mitigations)
13. [Bill of Materials](#13-bill-of-materials)
14. [Operational Benefits](#14-operational-benefits)
15. [Planned Repository Structure](#15-planned-repository-structure)
16. [Related Work](#16-related-work)
17. [Author and License](#17-author-and-license)

---

## 1. Problem and Solution

Small and medium warehouses often run standalone conveyor lines driven by isolated microcontrollers. They automate sorting but give supervisors no live data.

| Problem | Consequence | How this design addresses it |
|---------|-------------|------------------------------|
| **Manual shift logging**: counts appear only on a local LCD | Hourly throughput unknown until the end-of-shift tally | Counters and yield published every second to a Node-RED dashboard and stored in InfluxDB |
| **Unplanned motor failures**: belt misalignment and bearing wear raise current and temperature before a stall | Maintenance only after a breakdown | ACS712 current and DS18B20 temperature monitoring with threshold alerts |
| **Bin overflow**: a full bin goes unnoticed | Packages pile up at the diverter, causing jams and damaged goods | Bin-level sensors raise an alert when a bin stays blocked for more than 3 s |

**Approach.** Real-time control and network communication are split across two processors:

- **ATmega32** runs the deterministic field loop: IR entry/exit sensing, ultrasonic height measurement, inductive metal detection, PWM control of the belt motor and diverter servo.
- **ESP32-S3** is the edge gateway. It receives frames over UART and publishes them to a Mosquitto broker over MQTT.

Sorting decisions always run locally on the ATmega32, so a Wi-Fi outage never stops the line.

## 2. Engineering Objectives

| # | Objective | Target |
|---|-----------|--------|
| 1 | Deterministic sorting into Bin A (metal), Bin B (non-metal) and Reject (oversized) | Sensor-to-actuator reaction time under **50 ms** |
| 2 | Continuous shift telemetry to a Node-RED dashboard | Counters, sorting yield and belt PWM at **1 s** refresh |
| 3 | Predictive fault alerts from motor current and temperature | Alert above **2.5 A** or **65 °C** |
| 4 | Safe remote control | Remote PWM speed of **40% to 100%**; hardwired E-Stop on **INT0** always active |

## 3. System Architecture

Four layers, from field devices up to the operator interface:

![Four-layer architecture](images/fig1_architecture.png)

*Figure 1: Four-layer architecture separating real-time sorting control from IIoT telemetry.*

| Layer | Hardware / software | Responsibility |
|-------|---------------------|----------------|
| 1. Field | IR, HC-SR04, LJ12A3, ACS712, DS18B20, L298N, MG996R | Sense packages and machine health, drive belt and diverter |
| 2. Control | ATmega32 @ 16 MHz | Sorting loop, PWM, E-Stop interrupt, local LCD |
| 3. Gateway | ESP32-S3 | JSON framing, flash ring-buffer, TLS MQTT client, watchdog |
| 4. Server | Mosquitto, Node-RED, InfluxDB | Message routing, shift history, dashboard, notifications |

## 4. Components

| Subsystem | Component | Function |
|-----------|-----------|----------|
| Main controller | ATmega32 (16 MHz AVR) | Sensor polling, Timer0/Timer1 PWM, local LCD, INT0 hardware stop |
| Edge gateway | ESP32-S3 Wi-Fi SoC | Parses UART frames, buffers offline logs in SPI flash, keeps an encrypted MQTT connection |
| Sorting sensors | IR sensor, HC-SR04, LJ12A3-4-Z | Package arrival, height in cm, metal detection (opto-isolated NPN output) |
| Health and bin sensors | ACS712 (5 A), DS18B20, IR | Motor current, casing temperature, bin fullness |
| Actuators and drivers | L298N + 12V DC motor, MG996R servo | Variable-speed belt; diverter at 0°, 45° or 90° with flyback protection |
| Backend and UI | Mosquitto, Node-RED, InfluxDB | Message routing, time-series storage, live gauges, fault notifications |

## 5. Power Distribution and Signal Isolation

![Power distribution and signal isolation](images/fig2_power_interfacing.png)

*Figure 2: Proposed power rails and signal isolation.*

| Element | Role |
|---------|------|
| 12V / 5A SMPS | Main supply; feeds the L298N motor driver directly |
| LM2596 buck regulator | Servo and sensor rail |
| LM7805 regulator | 5V logic rail (ATmega32, LCD) |
| PC817 optocoupler | Isolates the 12V inductive sensor output from the ATmega32 input |
| Level shifter | Converts the 5V ATmega32 UART to the 3.3V ESP32-S3 |
| Schottky flyback diodes | Absorb back-EMF across the motor terminals |
| Separate ground returns | Keep logic and motor return currents apart |

## 6. Sorting Logic

The sorting rules are inherited from the Task 3 conveyor design (height limit 15 cm):

| Height (HC-SR04) | Material (inductive) | Servo | Destination |
|------------------|----------------------|-------|-------------|
| ≤ 15 cm | Metal | 45° | Bin A (accept) |
| ≤ 15 cm | Non-metal | 0° | Bin B (accept) |
| > 15 cm | Any | 90° | Reject bin (alarm) |

## 7. Data Pipeline and MQTT Design

![Telemetry pipeline](images/fig3_pipeline.png)

*Figure 3: End-to-end telemetry publishing, threshold alerting and downlink command flow.*

The ATmega32 sends **checksum-verified ASCII frames at 115200 bps** over a level-shifted UART link whenever a package is sorted and every 1000 ms in steady operation. The ESP32-S3 converts them to JSON and publishes them:

| Topic | QoS | Direction | Trigger | Content |
|-------|-----|-----------|---------|---------|
| `warehouse/line1/telemetry` | 0 | Publish | 1 Hz periodic | Belt PWM %, motor current (A), motor temperature (°C), uptime (s) |
| `warehouse/line1/events` | 1 | Publish | Each package clearing the gate | Height (cm), metal flag, destination bin, cumulative shift counters |
| `warehouse/line1/alerts` | 2 | Publish | Threshold breach | Alert type, measured value, timestamp |
| `warehouse/line1/cmd` | 1 | Subscribe | Operator action | Validated JSON commands: belt speed duty cycle, counter reset |

**Why these QoS levels?** Telemetry is replaced every second, so a lost sample is harmless (QoS 0). Events are counted, so they must arrive at least once (QoS 1). Alarms must arrive exactly once (QoS 2). Commands are re-sent safely (QoS 1).

<details>
<summary><b>Example payloads</b> (illustrative; the field names are a proposal)</summary>

```json
// warehouse/line1/telemetry
{ "pwm_pct": 75, "current_a": 1.4, "temp_c": 48.2, "uptime_s": 3721 }

// warehouse/line1/events
{ "height_cm": 8.4, "metal": true, "bin": "A", "counters": { "A": 129, "B": 214, "reject": 9 } }

// warehouse/line1/alerts
{ "type": "over_current", "value_a": 2.7, "limit_a": 2.5, "duration_s": 1.6 }

// warehouse/line1/cmd  (firmware accepts 40 to 100 only)
{ "pwm_pct": 60 }
```

</details>

**Command safety.** The gateway validates command bounds in firmware (speed limited to 40% to 100%). The physical E-Stop stays wired to INT0 and works regardless of any network command.

## 8. Alerting

![Alert logic](images/fig4_alert_logic.png)

*Figure 4: Alert conditions and notification path.*

| Alert | Condition | Delivery |
|-------|-----------|----------|
| Over-current | Motor current above **2.5 A** for more than **1.5 s** | `alerts` topic (QoS 2), email / bot |
| Over-temperature | Casing temperature above **65 °C** | `alerts` topic (QoS 2), email / bot |
| Bin full | Bin level sensor obstructed for more than **3 s** | `alerts` topic (QoS 2), email / bot |

## 9. Dashboard Concept

![Dashboard mockup](images/fig6_dashboard_mockup.png)

*Figure 5: Illustrative Node-RED dashboard layout. All values are sample data for the mockup, not measurements.*

| Widget | Source topic | Shows |
|--------|--------------|-------|
| Bin counters and yield | `events` | Packages per bin and sorting yield |
| Motor current and temperature | `telemetry` | Live values with the alert limits marked |
| Belt PWM duty | `telemetry` | Current speed setting |
| Bin level | sensor data via `telemetry` / `alerts` | Fullness of the three output bins |
| Throughput chart | InfluxDB | Items per minute over the shift |

## 10. Implementation Plan

![Project timeline](images/fig5_timeline.png)

*Figure 6: Four-week timeline.*

| Week | Work package | Tasks | Completion check |
|------|--------------|-------|------------------|
| 1 | Hardware assembly and schematic | Build the miniature 12V DC conveyor, wire ATmega32, L298N and sensors, verify PC817 isolation | Stable 5V/12V rails; noise-free sensor triggers |
| 2 | ATmega32 real-time firmware | Bare-metal C drivers for ultrasonic echo timing, Timer0/Timer1 PWM, INT0 E-Stop, UART framing | Sorting accuracy of at least 98% at 20 items/min |
| 3 | ESP32 gateway and dashboard | UART parser, SPI flash ring-buffer, TLS MQTT client, Node-RED + InfluxDB views | Dashboard latency under 500 ms; 0 dropped events |
| 4 | Fault testing and final report | Stall-current cutoff, Wi-Fi disconnect recovery, bin-full alert checks, calibration results | 100% alert triggering and offline-buffer recovery |

## 11. Validation Tests

| Test | Method | Pass criterion |
|------|--------|----------------|
| Sorting accuracy | Run metal, non-metal and oversized samples at 20 items/min | At least 98% routed correctly |
| Reaction time | Measure sensor trigger to servo movement | Under 50 ms |
| Dashboard latency and loss | Compare ATmega32 counters with dashboard records | Latency under 500 ms; 0 dropped events |
| Over-current and over-temperature alerts | Induce a motor stall; heat the probe | Alert published in 100% of trials |
| Bin-full alert | Obstruct a bin sensor for more than 3 s | Alert published in 100% of trials |
| Wi-Fi dropout recovery | Disconnect Wi-Fi during a run, then restore it | Buffered records flushed; sorting never interrupted |
| E-Stop priority | Press the E-Stop during an active remote speed command | Belt halts regardless of network state |

## 12. Risks and Mitigations

| Risk | Failure mechanism | Mitigation in the design |
|------|-------------------|--------------------------|
| Wi-Fi packet loss | Steel racking and switching noise cause broker disconnects | Sorting runs locally on the ATmega32; unsent JSON records go to an ESP32 flash ring-buffer and are flushed on reconnect |
| Motor PWM noise on sensors | Back-EMF spikes cause false triggers on echo or IR pins | PC817 optocoupler on the 12V inductive sensor, Schottky flyback diodes, separate logic and motor ground returns |
| Unauthorized remote commands | Unauthenticated messages change belt speed or stop the line | TLS 1.2 with per-device MQTT credentials, command bounds checked in firmware, hardwired E-Stop on INT0 |

## 13. Bill of Materials

| # | Item | Qty | Role |
|---|------|-----|------|
| 1 | ATmega32A microcontroller + 16 MHz crystal | 1 | Real-time conveyor and sorting control |
| 2 | ESP32-S3 DevKitC | 1 | IIoT gateway, JSON serializer, TLS MQTT client |
| 3 | 12V DC geared motor + L298N dual H-bridge | 1 | PWM-controlled belt drive |
| 4 | MG996R metal-gear servo | 1 | Three-position diverter paddle |
| 5 | IR obstacle sensors + HC-SR04 + LJ12A3 | 6 | Entry/exit detection, height, metal and bin sensing |
| 6 | ACS712 (5 A) current sensor + DS18B20 probe | 1 set | Motor load and thermal monitoring |
| 7 | 12V/5A SMPS + LM7805 + LM2596 regulators | 1 set | Power rails for logic, sensors, servo and motor |

## 14. Operational Benefits

| Benefit | What it means |
|---------|---------------|
| Proactive fault prevention | Current and temperature trends reveal belt binding or overload early, so maintenance is scheduled before burnout |
| Automated shift reporting | InfluxDB logging removes manual tally errors and gives accurate hourly throughput and reject ratios |
| Low-cost retrofit | UART and non-invasive Hall-effect current sensing upgrade an existing line without replacing motors or frames |

## 15. Planned Repository Structure

```text
.
├── README.md
├── docs/
│   └── Task4_Mini_Project_Proposal.pdf
├── images/                  # diagrams used in this README
├── firmware/
│   ├── atmega32/            # bare-metal C: sorting loop, PWM, INT0, UART framing
│   └── esp32s3/             # UART parser, flash ring-buffer, MQTT client
├── dashboard/
│   └── node-red/            # exported flows
├── hardware/
│   └── schematics/          # wiring and power diagrams
└── tests/                   # fault-injection and validation logs
```

At this stage only `docs/` and `images/` exist. The other folders show the intended layout once implementation starts.

## 16. Related Work

This proposal builds on the author's **ATmega32 Automated Conveyor Belt Sorting System** (Task 3): same sensors, pin mapping and decision logic, with the IoT layer added on top.

## 17. Author and License

**Mohamed Essam Refaat**
CodeAlpha Robotics & Automation Intern | ID: CA/DF1/440462

- LinkedIn: `<add your LinkedIn profile link>`
- GitHub: `<[add your GitHub profile link](https://github.com/mohamedassam16-art/CodeAlpha_Robotics_Automation)>`


---

*Prepared as part of the CodeAlpha Virtual Robotics & Automation Internship, November 2026.*
