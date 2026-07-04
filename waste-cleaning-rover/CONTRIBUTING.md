# Contributing to Waste Cleaning Rover

Welcome to the team! This document outlines the workflow for all three sub-teams: **Mechanical**, **Electrical**, and **Software**.

---

## Sub-Team Ownership

### Mechanical Team

- **Owns:** `docs/mechanical/`, `hardware/chassis/`, `hardware/arm/`, `hardware/conveyor/`, `simulation/urdf/`
- **Deliverables:** CAD files, URDF/Xacro robot description, BOM (Bill of Materials), assembly guides
- **Tools:** Fusion 360 / SolidWorks for CAD → export STEP + URDF

### Electrical Team

- **Owns:** `docs/electrical/`, `hardware/power/`, `hardware/sensors/`, `hardware/embedded/stm32/`, `hardware/embedded/esp32/`
- **Deliverables:** Wiring schematics, PDB design, STM32F4 micro-ROS firmware, ESP32 diagnostics firmware, sensor calibration
- **Tools:** KiCad for schematics, STM32CubeIDE + micro-ROS for firmware, Arduino IDE / ESP-IDF for ESP32

### Software Team

- **Owns:** `src/`, `config/`, `models/`, `simulation/gazebo/`, `simulation/pybullet/`, `scripts/`, `tests/`
- **Deliverables:** ROS 2 packages, SLAM config, Nav2 tuning, YOLOv8s training pipeline, arm IK solver, Gazebo worlds
- **Tools:** ROS 2 Humble, PyTorch, Ultralytics, Isaac ROS, Gazebo Ignition Fortress

---

## Git Workflow

### Branch naming convention

```text
<team>/<type>/<short-description> Examples:
  mechanical/feat/rocker-bogie-urdf
  electrical/feat/stm32-micro-ros-init
  electrical/fix/pdb-voltage-rail
  software/feat/yolov8-waste-detection
  software/fix/nav2-teb-params
  software/docs/slam-setup-guide
```

Types: `feat`, `fix`, `docs`, `test`, `chore`, `refactor`

### Pull Request rules

- Every PR requires **at least 1 review** from a teammate (same or adjacent sub-team)
- PRs touching `src/` require a software team review
- PRs touching `hardware/embedded/` require an electrical team review
- PRs touching `simulation/urdf/` require both mechanical AND software review (joint ownership)
- Merge strategy: **Squash and merge** to keep `main` history clean

### Protected branches

- `main` — stable, demo-ready state. Never push directly.
- `dev` — integration branch. All sub-team branches merge here first.

---

## File Conventions

| Type | Convention |
|---|---|
| ROS 2 packages | snake_case (e.g., `waste_detection`) |
| Python files | snake_case (e.g., `infer_yolo.py`) |
| Config files | YAML, kebab-case (e.g., `nav2-params.yaml`) |
| URDF/Xacro | kebab-case (e.g., `rocker-bogie.urdf.xacro`) |
| CAD exports | `<part-name>_v<version>.step` |
| Datasets | Never commit raw images to git — use `data/` with `.gitignore`. Store large files in shared drive / DVC. |
| Model weights | Never commit `.pt` or `.engine` to git — store in `models/weights/` which is gitignored. |

---

## Testing Requirements

- All new ROS 2 nodes must have a corresponding test in `tests/unit/`
- Integration tests live in `tests/integration/` and run the full pipeline in simulation
- Run `make test` before opening any PR to `dev`

---

## Issue Tracking

Use GitHub Issues with labels:

- `mechanical` / `electrical` / `software` — sub-team
- `bug` / `enhancement` / `documentation` / `hardware` — type
- `priority:high` / `priority:medium` / `priority:low`

---

## Communication

- **Mechanical ↔ Electrical interface:** URDF joint definitions + actuator specs must be agreed upon before firmware is written. Use `docs/mechanical/arm/README.md` as the single source of truth for arm DOF and torque specs.
- **Electrical ↔ Software interface:** micro-ROS topic names and message types are defined in `src/control/motor_interface/README.md`. Any change requires cross-team sign-off.
- **Weekly sync:** All three teams sync on `dev` branch status weekly.
