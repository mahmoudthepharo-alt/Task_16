# Task_16 — Gazebo Plugins & ROS–Gazebo Bridge

ROS 2 (Jazzy) + Gazebo Harmonic package implementing a differential-drive
robot with a LiDAR sensor, fully bridged to ROS 2.

## Package contents
```
task_16_diffdrive_lidar/
├── package.xml
├── CMakeLists.txt
├── urdf/
│   ├── robot.urdf.xacro   # body, wheels, joints, lidar link (starter model)
│   └── robot.gazebo       # <-- Gazebo plugins added: DiffDrive, JointStatePublisher,
│                          #     PosePublisher, GPU LiDAR sensor
├── config/
│   └── gz_bridge.yaml     # <-- ros_gz_bridge topic map (/cmd_vel, /odom, /tf,
│                          #     /joint_states, /scan, /clock)
├── worlds/
│   └── task16_world.sdf   # simple ground-plane world
├── rviz/
│   └── task16.rviz        # RobotModel + LaserScan + TF display config
└── launch/
    └── task16.launch.py   # <-- single launch file: Gazebo, robot_state_publisher,
                            #     spawn, bridge, RViz (toggle with use_rviz)
```

## Build
```bash
cd ~/ros2_ws/src
# copy/extract task_16_diffdrive_lidar/ here
cd ~/ros2_ws
colcon build --packages-select task_16_diffdrive_lidar
source install/setup.bash
```

## Run everything with one command
```bash
ros2 launch task_16_diffdrive_lidar task16.launch.py
# disable RViz:
ros2 launch task_16_diffdrive_lidar task16.launch.py use_rviz:=false
```

## Verify
```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.3}, angular: {z: 0.2}}" -r 10
ros2 topic echo /odom
ros2 topic hz /scan
ros2 topic echo /joint_states
```

## Notes / assumptions
- Only the task PDF was provided in this conversation (no starter package
  attachment came through), so a minimal but complete differential-drive
  robot (`robot.urdf.xacro`) was authored from scratch to the same
  link/joint naming the task expects (`left_wheel_joint`, `right_wheel_joint`,
  `base_link`, `lidar_link`), so `robot.gazebo` plugs in directly.
- Plugin names use the Gazebo **Harmonic** (`gz-sim-*-system`) convention,
  matching the resources listed in the task PDF.
- Swap `worlds/task16_world.sdf` for the official provided world file if you
  have one — the launch file just points to whatever file is in `worlds/`.
