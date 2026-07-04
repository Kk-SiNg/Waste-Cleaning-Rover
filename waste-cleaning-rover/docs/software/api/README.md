# ROS 2 API Reference

**Owner:** Software Team

Single source of truth for all cross-team ROS 2 interfaces.

| Topic | Type | Publisher | Subscriber |
|---|---|---|---|
| /waste_detections | vision_msgs/Detection3DArray | waste_detection | arm_controller |
| /cmd_vel | geometry_msgs/Twist | nav2 | stm32 |
| /arm/joint_commands | sensor_msgs/JointState | arm_controller | stm32 |
| /battery_status | sensor_msgs/BatteryState | esp32 | nav2 |
| /e_stop | std_msgs/Bool | obstacle_avoidance | stm32 |
| /ultrasonic/distances | sensor_msgs/Range | esp32 | obstacle_avoidance |