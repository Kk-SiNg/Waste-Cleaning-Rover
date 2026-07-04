---
name: generate-cleaning-bot-scaffold
description: Creates a highly structured, competition-grade directory for an autonomous waste-collecting and segregating mobile robot (rover). Use this when the user asks to scaffold a robotics project involving rocker-bogie mechanisms, computer vision, robotic arms, or environmental competition parameters.
---
# Cleaning Bot Project Scaffolding Instructions

When triggered, your task is to create a robust directory tree for a complex robotics project. This project tackles decentralized waste collection using computer vision, navigation, and manipulation (robotic arms/conveyor belts).

**Agent Autonomy Directive:** The structure below is the gold standard baseline. You are fully authorized to dynamically add, rename, or modify folders and standard placeholder files based on the user's specific prompt. If they mention specific hardware (like an RP2040 microcontroller or RoboClaw drivers) or specific frameworks (like ROS 2, PyTorch, or OpenCV), adapt the generated files to match those requirements.

Use your filesystem tools to create this directory tree in the target directory (default to `cleaning_bot_workspace`).

📂 [project_root]
 ┣ 📂 config/               # YAML/JSON configurations for hardware (motor driver limits, PID tunings, Nav2 parameters)
 ┣ 📂 data/                 # Datasets for CV (e.g., raw and labeled images of litter vs. environment for training)
 ┣ 📂 docs/                 # Competition guidelines (IEEE, eYRC), CAD files, wiring schematics, and mechanical assembly
 ┣ 📂 hardware/             # Low-level embedded systems code (e.g., C/C++ firmware for microcontrollers interfacing with sensors)
 ┣ 📂 models/               # Weights and architecture definitions for the waste classification AI
 ┣ 📂 simulation/           # Gazebo/Webots worlds and URDF/Xacro files defining the rocker-bogie and arm links/joints
 ┣ 📂 scripts/              # Bash/Python utility scripts for data parsing (e.g., pandas manipulation), building, and deploying
 ┣ 📂 src/                  # Main software modules (ROS 2 package style)
 ┃ ┣ 📂 control/            # Rocker-bogie kinematics, differential steering, and motor driver interfaces
 ┃ ┣ 📂 manipulation/       # Robotic arm inverse kinematics and ramp/conveyor belt logic
 ┃ ┣ 📂 navigation/         # SLAM, human/obstacle avoidance, and path-planning algorithms
 ┃ ┗ 📂 perception/         # Camera drivers, object detection pipelines, and waste segregation logic
 ┣ 📂 tests/                # Unit testing and hardware-in-the-loop integration tests
 ┣ 📜 Makefile              # Quick automation commands (`make build`, `make sim`, `make train`)
 ┣ 📜 README.md             # Project overview, architecture, and setup instructions
 ┗ 📜 requirements.txt      # Python dependencies for ML, vision, and data processing

## Execution Steps

1. Parse the user's prompt to determine the target directory name and any specific hardware/software preferences.
2. Dynamically adjust the baseline directory tree above to fit the user's explicit needs.
3. Execute terminal commands to create the root directory and all subdirectories.
4. Generate intelligent placeholder files. For example, create a `README.md` outlining the IEEE/competition scope, and a `hardware/README.md` noting embedded requirements.
5. Output a summary to the user explaining the tailored structure and suggest a logical starting point (e.g., defining the URDF for the rocker-bogie or training the vision model).
