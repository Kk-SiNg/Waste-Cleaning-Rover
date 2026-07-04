# Arm Controller — 4-DOF Inverse Kinematics

**Owner:** Software Team — Manipulation  
**Status:**  Not started

---

## Overview

ROS 2 package that computes 4-DOF inverse kinematics for the robotic arm and sends joint position commands to the STM32F4 via micro-ROS. Also handles ArUco-guided precision targeting for the final pick approach.

## Arm Kinematics

The arm has 4 joints:

```bash
Base (J0, yaw) → Shoulder (J1) → Elbow (J2) → Gripper (J3)
```

For a pick operation given a target point `(x, y, z)` in the robot base frame:

1. **J0** rotates the base to align azimuth
2. **J1 + J2** solve the 2-link planar IK for reach and height
3. **J3** opens/closes the gripper

### IK Method

- Closed-form geometric IK for J0–J2 (fast, deterministic)
- PyBullet used for prototyping and collision checking (see `simulation/pybullet/`)
- No external IK library dependency in production — pure Python math

## Pick Sequence

```bash
1. waste_detection publishes target (x, y, z) in /map frame
2. arm_controller transforms target to /base_link frame
3. IK solver computes J0, J1, J2 positions
4. Approach: open gripper, move to pre-grasp pose (10cm above target)
5. Fine approach: ArUco marker on tray guides final 3cm descent
6. Grasp: close gripper
7. Retract: lift arm to carry pose
8. Deposit: rotate to belt tray, open gripper
9. Return to idle pose
```

## ROS 2 Interface

### Subscribed Topics

| Topic | Type | Description |
|---|---|---|
| `/arm/pick_target` | `geometry_msgs/PointStamped` | World-frame pick location |
| `/aruco/arm_target_pose` | `geometry_msgs/PoseStamped` | ArUco-refined target pose |

### Published Topics

| Topic | Type | Description |
|---|---|---|
| `/arm/joint_commands` | `sensor_msgs/JointState` | → STM32F4 via micro-ROS |
| `/arm/status` | `std_msgs/String` | IDLE / APPROACHING / GRASPING / RETRACTING |

### Actions

| Action | Type | Description |
|---|---|---|
| `/arm/pick` | Custom `PickAction` | Full pick-and-deposit sequence |

## PyBullet Prototyping

Before deploying on hardware, test IK solutions in PyBullet:

```bash
make pybullet-arm
```

See `simulation/pybullet/arm_ik_proto.py`

## Files

```bash
src/manipulation/arm_controller/
├── arm_controller/
│   ├── __init__.py
│   ├── arm_controller_node.py    # Main ROS 2 node + action server
│   ├── ik_solver.py              # Geometric IK (pure Python)
│   ├── pick_sequence.py          # Pick state machine
│   └── aruco_approach.py         # ArUco-guided final approach
├── launch/
│   └── arm.launch.py
├── action/
│   └── PickAction.action
├── package.xml
├── setup.py
└── README.md (this file)
```
