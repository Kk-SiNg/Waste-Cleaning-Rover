# Waste Cleaning Rover

> An autonomous mobile robot for outdoor urban waste collection and segregation — targeting IEEE Environmental Track and aligned with Razorpay's Urban Infrastructure problem space.

---

## Project Overview

The Waste Cleaning Rover is a fully autonomous ground vehicle designed to detect, collect, and segregate litter in outdoor urban/semi-urban environments (parks, roadsides, college campuses). It combines a rocker-bogie chassis for uneven terrain traversal, a computer vision pipeline for waste identification, a 4-DOF robotic arm for pickup, and an internal conveyor belt for 3-class waste segregation.

---

## Competition Scope

| Competition | Status | Notes |
|---|---|---|
| **IEEE Environmental Track** | Primary target | Full design freedom, research paper + demo |
| **eYRC (IIT Bombay)** | Parallel (theme-dependent) | Adapt if theme aligns |
| **Huawei Cloud-Garbage Sorting Cup** | Stretch | CV/cloud inference angle |

**Problem Alignment:** Razorpay — Consumer Services / Urban Infrastructure: *Inefficiencies in decentralized waste collection and the high overhead of manual environmental tracking.*

---

## System Architecture

```bash
┌─────────────────────────────────────────────────────────────┐
│                    JETSON ORIN NX                           │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐    │
│  │  PERCEPTION  │  │  NAVIGATION  │  │  MANIPULATION   │    │
│  │  YOLOv8s     │  │  Isaac SLAM  │  │  Arm IK (4-DOF) │    │
│  │  Material    │  │  Nav2 TEB    │  │  Conveyor Sort  │    │
│  │  Classifier  │  │  Obstacle    │  │  ArUco Docking  │    │
│  └──────┬───────┘  └──────┬───────┘  └───────┬─────────┘    │
│         └─────────────────┴──────────────────┘              │
│                    ROS 2 Humble                             │
└────────────────────────┬────────────────────────────────────┘
                         │ micro-ROS (USB Serial)
              ┌──────────┴───────────┐
              │      STM32F4         │           ┌──────────┐
              │  Motor/Arm/Belt      │           │  ESP32   │
              │  Ultrasonic Stop     │           │ Telemetry│
              └──────────────────────┘           │ WiFi Diag│
                                                 └──────────┘
```

---

## Hardware Stack

| Component | Specification |
|---|---|
| **Chassis** | Custom rocker-bogie (6-wheel, passive suspension) |
| **Compute** | NVIDIA Jetson Orin NX |
| **Primary Camera** | ZED 2 Stereo Camera |
| **LiDAR** | RPLiDAR A1 (2D, 360°) |
| **IMU** | Onboard / external 9-DOF IMU |
| **Robotic Arm** | 4-DOF (base yaw + shoulder + elbow + gripper) |
| **Gripper** | Hybrid jaw + scoop |
| **Collection** | Internal conveyor belt → 3-bin segregation |
| **MCU (primary)** | STM32F4 via micro-ROS |
| **MCU (telemetry)** | ESP32 (WiFi diagnostics + ultrasonic ring) |
| **Power** | 6S LiPo (22.2V), 10,000–15,000mAh, regulated PDB |
| **Fiducials** | ArUco markers (docking + arm workspace targeting) |

---

## Software Stack

| Layer | Technology |
|---|---|
| **OS / Middleware** | ROS 2 Humble (Ubuntu 22.04) |
| **SLAM (primary)** | Isaac ROS Visual SLAM (GPU-accelerated) |
| **SLAM (fallback)** | SLAM Toolbox |
| **Navigation** | Nav2 with TEB local planner |
| **Waste Detection** | YOLOv8s (TensorRT, fine-tuned on TACO + custom dataset) |
| **Material Sensor Fusion** | IR reflectance + weight sensor → 3-class disambiguation |
| **Arm IK** | Custom 4-DOF solver + servo control via STM32 |
| **Simulation** | Gazebo Ignition Fortress + PyBullet (arm IK prototyping) |
| **ML Training** | PyTorch + Ultralytics, fine-tuned from TACO/OpenLitterMap |

---

## Repository Structure

```bash
waste-cleaning-rover/
├── .github/              # GitHub templates and workflows
├── config/               # YAML configurations (Nav2, SLAM, hardware, YOLO)
├── data/                 # Datasets: raw, labeled, train/val/test splits
├── docs/                 # Sub-team documentation
│   ├── mechanical/       # Chassis, arm, conveyor design docs & CAD refs
│   ├── electrical/       # Power, wiring schematics, sensor datasheets
│   ├── software/         # Architecture diagrams, ROS 2 API reference
│   └── competitions/     # IEEE, eYRC, Huawei guidelines & notes
├── hardware/             # BOM, specs, and embedded firmware
│   └── embedded/         # STM32F4 (micro-ROS) + ESP32 (diagnostics)
├── models/               # ML weights (.pt / TensorRT .engine) + training configs
├── scripts/              # Setup, data processing, and deployment utilities
├── simulation/           # Gazebo Ignition worlds + URDF/Xacro + PyBullet
├── src/                  # ROS 2 packages
│   ├── perception/       # Waste detection, material classifier, ArUco handler
│   ├── navigation/       # SLAM config, Nav2 TEB, obstacle avoidance
│   ├── manipulation/     # Arm controller, conveyor/segregation logic
│   └── control/          # STM32 micro-ROS bridge, ESP32 diagnostics
└── tests/                # Unit and integration tests
```

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/<org>/waste-cleaning-rover.git
cd waste-cleaning-rover

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Build ROS 2 workspace
make build

# 4. Launch simulation
make sim

# 5. Launch full stack (hardware)
make launch
```

---

## Team Structure

| Sub-team | Responsibility | Key directories |
|---|---|---|
| **Mechanical** | Chassis, arm, conveyor, CAD | `docs/mechanical/`, `hardware/chassis/`, `hardware/arm/`, `simulation/urdf/` |
| **Electrical** | Power system, wiring, sensor integration, embedded firmware | `docs/electrical/`, `hardware/power/`, `hardware/embedded/` |
| **Software** | ROS 2, SLAM, Nav2, CV pipeline, arm IK | `src/`, `config/`, `models/`, `simulation/gazebo/` |

See [CONTRIBUTING.md](CONTRIBUTING.md) for workflow guidelines.

---

## License

MIT License — see [LICENSE](LICENSE) for details.
