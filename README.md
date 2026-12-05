# ros2-my-robot

My own implementation of the Udemy course **ROS 2 for Beginners Level 2** (Edouard Renard, ROS 2 Jazzy) final project: a mobile manipulator described with URDF/Xacro, shown in RViz, and simulated in Gazebo (gz sim).

This repository was uploaded before comparing the work with the instructor’s reference solution.

The earlier turtlesim course project is in a separate repository: [ros2-my-turtlesim](https://github.com/SkateMQ/ros2-my-turtlesim).

## Packages

- `my_robot_description` — robot model (mobile base, arm, and camera), RViz config, and display launch files
- `my_robot_bringup` — Gazebo world, `ros_gz` bridge configuration, and the simulation launch file

## Run

These packages can be placed in a ROS 2 Jazzy workspace `src` folder, then:

```bash
colcon build --packages-select my_robot_description my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup my_robot_gazebo.launch.xml
```
