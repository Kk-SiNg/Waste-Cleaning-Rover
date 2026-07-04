# Motor Interface - micro-ROS Bridge

**Owner:** Software + Electrical (joint)

Runs micro-ROS agent on Jetson, bridging ROS 2 to STM32F4.

Launch:
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0 -b 921600