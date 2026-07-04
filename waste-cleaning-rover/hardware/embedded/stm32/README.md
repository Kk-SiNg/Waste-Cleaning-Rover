# STM32F4 — Primary Motor/Arm Controller

**Owner:** Electrical Team  
**Status:**  Not started

---

## Role

The STM32F4 is the **real-time embedded controller** for all safety-critical actuators. It runs **micro-ROS** and communicates with the Jetson Orin NX as a first-class ROS 2 node over USB serial.

## Responsibilities

| Task | Detail |
|---|---|
| Wheel motor PWM | 6× DC motor PWM via motor driver (e.g., RoboClaw 2×30A) |
| Wheel encoder reading | Quadrature encoder feedback → odometry |
| Arm servo control | 4× PWM channels (J0–J3) |
| Conveyor belt control | 1× DC motor PWM |
| Emergency stop relay | GPIO → cuts motor rail on `/e_stop` topic |
| Ultrasonic trigger/echo | 4–6× HC-SR04 polling (hand off to ESP32 alternatively) |

---

## micro-ROS Interface

### Subscribed Topics

| Topic | Type | Description |
|---|---|---|
| `/cmd_vel` | `geometry_msgs/Twist` | Wheel velocity commands from Nav2 |
| `/arm/joint_commands` | `sensor_msgs/JointState` | Arm servo positions |
| `/conveyor/speed` | `std_msgs/Float32` | Belt speed (0.0–1.0) |
| `/e_stop` | `std_msgs/Bool` | Emergency stop command |

### Published Topics

| Topic | Type | Description |
|---|---|---|
| `/wheel_odom` | `nav_msgs/Odometry` | Encoder-based odometry |
| `/arm/joint_states` | `sensor_msgs/JointState` | Current arm servo positions |

---

## Hardware Setup

- **Board:** STM32F4 Discovery / Nucleo-F446RE (TBD)
- **Toolchain:** STM32CubeIDE + micro-ROS on FreeRTOS
- **Connection to Jetson:** USB-C Serial (micro-ROS agent runs on Jetson)
- **Motor driver:** RoboClaw 2×30A (×2 for 4 wheels) or VNH5019 individual drivers

---

## Firmware Structure

```bash
hardware/embedded/stm32/
├── Core/
│   ├── main.c                  # FreeRTOS + micro-ROS init
│   ├── motor_control.c/.h      # PWM + encoder logic
│   ├── arm_servo.c/.h          # Servo PWM channels
│   └── estop.c/.h              # Emergency stop handler
├── microros/                   # micro-ROS transport layer
├── CMakeLists.txt
└── README.md (this file)
```

## Getting Started

1. Install STM32CubeIDE
2. Clone micro-ROS for STM32:   [Follow the instructions](https://github.com/micro-ROS/micro_ros_stm32cubemx_utils)
3. Flash firmware via ST-Link V2
4. On Jetson: `ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0`
