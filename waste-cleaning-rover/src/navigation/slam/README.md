# SLAM — Isaac ROS Visual SLAM + SLAM Toolbox

**Owner:** Software Team — Navigation  
**Status:**  Not started

---

## Overview

The rover uses a **dual SLAM configuration**:

- **Primary:** Isaac ROS Visual SLAM (GPU-accelerated stereo-visual-inertial odometry on Jetson)
- **Fallback:** SLAM Toolbox (2D laser SLAM using RPLiDAR A1)

The primary provides 3D pose estimation robust to rocker-bogie tilt. The fallback provides a reliable 2D occupancy grid when visual SLAM fails (e.g., featureless walls, direct sunlight glare).

---

## Isaac ROS Visual SLAM (Primary)

### How it works

Uses ZED 2 stereo image pairs + IMU data. Runs GPU-accelerated optical flow on the Jetson Orin NX. Outputs:

- 6-DOF pose estimate (`/visual_slam/tracking/odometry`)
- Sparse 3D map of visual landmarks

### ROS 2 Topics

| Topic | Type | Description |
|---|---|---|
| `/zed2/zed_node/left/image_rect_color` | `sensor_msgs/Image` | Left stereo frame |
| `/zed2/zed_node/right/image_rect_color` | `sensor_msgs/Image` | Right stereo frame |
| `/zed2/zed_node/imu/data` | `sensor_msgs/Imu` | IMU input |
| `/visual_slam/tracking/odometry` | `nav_msgs/Odometry` | Output pose |
| `/visual_slam/map` | `sensor_msgs/PointCloud2` | Sparse visual map | ### Configuration
See `config/slam/isaac_visual_slam.yaml`

### Setup

```bash
# Install Isaac ROS Visual SLAM
sudo apt install ros-humble-isaac-ros-visual-slam

# Launch
ros2 launch isaac_ros_visual_slam isaac_ros_visual_slam_zed.launch.py
```

---

## SLAM Toolbox (Fallback)

### How it works

2D laser SLAM using RPLiDAR A1 scan data. Builds a 2D occupancy grid map. Used as fallback when visual SLAM tracking is lost, or for environments with clear 2D structure.

### ROS 2 Topics

| Topic | Type | Description |
|---|---|---|
| `/scan` | `sensor_msgs/LaserScan` | RPLiDAR A1 input |
| `/map` | `nav_msgs/OccupancyGrid` | 2D map output |
| `/slam_toolbox/pose` | `geometry_msgs/PoseWithCovarianceStamped` | 2D pose | ### Configuration
See `config/slam/slam_toolbox_params.yaml`

--- ## Switching Logic

A supervisor node (`slam_supervisor_node`) monitors Visual SLAM tracking quality (`/visual_slam/status`). If tracking confidence drops below threshold, it:

1. Activates SLAM Toolbox
2. Notifies Nav2 to switch odometry source
3. Logs the event to `/diagnostics`

--- ## Files

```
src/navigation/slam/
├── slam_supervisor/
│   ├── slam_supervisor_node.py
│   └── __init__.py
├── launch/
│   ├── visual_slam.launch.py
│   ├── slam_toolbox.launch.py
│   └── slam_bringup.launch.py    # Starts both + supervisor
├── package.xml
├── setup.py
└── README.md (this file)
```
