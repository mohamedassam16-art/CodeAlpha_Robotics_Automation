# Task 1: Robotics Applications in Autonomous Vehicles and Drones

> A research report on the shared architecture of self-driving cars and drones: perception, sensor fusion, planning and control, plus a look at real commercial deployments up to November 2026.

![Task](https://img.shields.io/badge/CodeAlpha-Task%201-blue)
![Format](https://img.shields.io/badge/format-PDF%20research%20report-informational)
![Length](https://img.shields.io/badge/length-9%20pages%20%7C%20~1650%20words-success)

| | |
|---|---|
| **Author** | Mohamed Essam Refaat (CA/DF1/440462) |
| **Area chosen** | Autonomous vehicles and drones |
| **Report** | [`docs/Task1_Research_Report.pdf`](docs/Task1_Research_Report.pdf) |
| **Video walkthrough** | [`video/CodeAlpha_Task1_Video.mp4`](video/CodeAlpha_Task1_Video.mp4) (silent slideshow, add narration before posting) |
| **Submitted** | 21 November 2026 |

![Sense-plan-act loop](images/fig2_sense_plan_act.png)

*Both platforms run on the same sense-plan-act loop.*

## Abstract

Autonomous ground vehicles and drones are mobile cyber-physical systems that perceive dynamic environments, plan collision-free trajectories and run closed-loop control without continuous human input. The report covers multimodal sensor fusion, SLAM, hierarchical motion planning and real-time chassis and flight control, then compares the two platforms and reviews commercial deployments, regulation and open challenges.

## Report at a Glance

| Item | Value |
|------|-------|
| Pages | 9 (cover, contents, 6 body pages, references) |
| Body length | About 1,650 words |
| Figures | 7 diagrams and charts |
| Tables | 2 comparison tables |
| References | 14 (books, IEEE papers, SAE J3016 and 2026 news and company sources) |

## Contents

| # | Section | What it covers |
|---|---------|----------------|
| 1 | Introduction | Why the two platforms are related; SAE J3016 levels |
| 2 | System architecture and perception | LiDAR, radar, cameras, ultrasonic, IMU/GNSS; sensor fusion (EKF/UKF); SLAM |
| 3 | Navigation, planning and control | A*, RRT*, MPC, obstacle avoidance; PID, drive-by-wire, cascaded drone control |
| 4 | Applications and deployments | Logistics, agriculture, inspection; Waymo robotaxis; delivery and spraying drones |
| 5 | Challenges | Edge cases, cybersecurity, regulation (FAA Part 108), privacy, liability |
| 6 | Future trends | Air-ground teams, end-to-end models, UAS traffic management |
| 7 | Conclusion | Summary |

## Selected Figures

| Levels of driving automation | Multi-sensor fusion |
|:---:|:---:|
| ![SAE levels](images/fig1_sae.png) | ![Sensor fusion](images/fig3_fusion.png) |

| Hierarchical motion planning | Cascaded drone control |
|:---:|:---:|
| ![Planning layers](images/fig4_planning.png) | ![Cascaded control](images/fig5_cascaded.png) |

| Waymo crash reductions (company data) | Delivery drone payloads |
|:---:|:---:|
| ![Waymo](images/fig6_waymo.png) | ![Payload](images/fig7_payload.png) |

## Key Findings

| Finding | Detail | Source type |
|---------|--------|-------------|
| Robotaxi scale | About 500,000 paid Waymo rides per week across ten US cities (March 2026) | Press report of company data |
| Reported safety | 82% fewer injury-causing and 95% fewer serious-injury-or-worse crashes than a human benchmark (271.3 M rider-only miles through June 2026) | Waymo-reported; independent verification still needed |
| Drone delivery growth | Amazon Prime Air planned expansion to nearly 500 US cities and towns by end of 2026; Uber and Zipline target 1 M deliveries per day by 2029 | Fortune, Aug 2026 |
| Payload limits | About 2.5 lb (Wing), 5 lb (Amazon MK30), 8 lb (Zipline Platform 2) | DroneXL |
| Agriculture | About 600,000 DJI spraying drones in 100+ countries | Manufacturer figure |
| Regulation | FAA Part 108 (routine BVLOS flights) under White House review since 10 July 2026, no publication date as of 17 November 2026 | UAV Coach |

## Topics and Methods Covered

| Area | Techniques |
|------|------------|
| Perception | LiDAR, radar, cameras, ultrasonic, IMU, GNSS/RTK |
| State estimation | Extended and Unscented Kalman Filters, particle filters, SLAM, loop closure |
| Planning | A*, Dijkstra, RRT*, Model Predictive Control, potential fields, Dynamic Window Approach |
| Control | PID, pure pursuit, Stanley, cascaded attitude and position loops, BLDC and ESC |
| Standards and policy | SAE J3016, FAA Part 108 |

## Limitations

- Deployment numbers change quickly and are dated November 2026.
- Safety and adoption figures come from operators and manufacturers and are labelled as such in the report.
- Some general engineering values (for example drone endurance of 20 to 45 minutes) are typical ranges, not cited measurements.

## Author

**Mohamed Essam Refaat** | CodeAlpha Robotics & Automation Intern | ID: CA/DF1/440462
