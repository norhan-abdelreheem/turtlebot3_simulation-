# TurtleBot3 Gazebo Simulation: SLAM & Autonomous Navigation (ROS 2 Jazzy)

[![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-blue.svg)](https://docs.ros.org/en/jazzy/)
[![Gazebo](https://img.shields.io/badge/Simulator-Gazebo%20Harmonic-orange.svg)](https://gazebosim.org/)
[![Robot](https://img.shields.io/badge/Robot-TurtleBot3%20Burger-green.svg)](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)

## Project Overview
This repository demonstrates **Simultaneous Localization and Mapping (SLAM)** and **Autonomous Navigation** using a **TurtleBot3 Burger** robot inside the `turtlebot3_house` **Gazebo Harmonic** environment with **ROS 2 Jazzy**.

The project consists of two main phases:
1. **Mapping (SLAM):** Spawning the TurtleBot3 inside `turtlebot3_house`, exploring the rooms using LiDAR (`/scan`) and odometry (`/odom`), building an occupancy grid map with **Cartographer**, and saving it with `nav2_map_server`.
2. **Autonomous Navigation (Nav2):** Loading the saved map (`maps/my_map.yaml`) into the **ROS 2 Navigation2 (Nav2)** stack, localizing the robot via **AMCL**, and autonomously planning obstacle-free paths to any target goal pose.

---

## Prerequisites & Setup

* **OS:** Ubuntu 24.04 / 24.10
* **ROS 2 Distribution:** ROS 2 Jazzy Jalisco
* **Simulator:** Gazebo Harmonic (`ros-jazzy-ros-gz`)
* **Navigation & SLAM:** `ros-jazzy-navigation2`, `ros-jazzy-nav2-bringup`, `ros-jazzy-slam-toolbox`, `cartographer_ros`

### Installation & Build

1. **Clone the repository:**
   ```bash
   git clone https://github.com/norhan-abdelreheem/turtlebot3_simulation-.git
   cd turtlebot3_simulation-
   ```

2. **Install dependencies and build the workspace:**
   ```bash
   chmod +x setup.sh
   ./setup.sh
   ```
   Or build manually after installing dependencies:
   ```bash
   source /opt/ros/jazzy/setup.bash
   colcon build --symlink-install
   source install/setup.bash
   export TURTLEBOT3_MODEL=burger
   ```

---

## Usage Instructions

### Phase 1: Environment Mapping (SLAM)

1. **Terminal 1 — Launch Gazebo (`turtlebot3_house`):**
   ```bash
   source /opt/ros/jazzy/setup.bash
   source ~/turtlebot3_simulation-/install/setup.bash
   export TURTLEBOT3_MODEL=burger
   ros2 launch turtlebot3_gazebo turtlebot3_house.launch.py
   ```

2. **Terminal 2 — Start SLAM (Cartographer + RViz2):**
   ```bash
   source /opt/ros/jazzy/setup.bash
   source ~/turtlebot3_simulation-/install/setup.bash
   export TURTLEBOT3_MODEL=burger
   ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True
   ```

3. **Terminal 3 — Teleoperate the Robot to Explore the House:**
   ```bash
   source /opt/ros/jazzy/setup.bash
   source ~/turtlebot3_simulation-/install/setup.bash
   export TURTLEBOT3_MODEL=burger
   ros2 run turtlebot3_teleop teleop_keyboard
   ```
   *Controls: `W` (Forward), `X` (Backward), `A` (Turn Left), `D` (Turn Right), `S` (Stop).*

4. **Terminal 4 — Save the Generated Map (before closing Gazebo/SLAM):**
   ```bash
   mkdir -p ~/turtlebot3_simulation-/maps
   source /opt/ros/jazzy/setup.bash
   ros2 run nav2_map_server map_saver_cli -f ~/turtlebot3_simulation-/maps/my_map
   ```
   This saves `maps/my_map.pgm` (occupancy grid image) and `maps/my_map.yaml` (map metadata).

5. Close all terminals (`Ctrl + C`) before proceeding to Phase 2.

---

### Phase 2: Autonomous Navigation (Nav2)

1. **Terminal 1 — Launch Gazebo (`turtlebot3_house` inside the main living room):**
   ```bash
   source /opt/ros/jazzy/setup.bash
   source ~/turtlebot3_simulation-/install/setup.bash
   export TURTLEBOT3_MODEL=burger
   ros2 launch turtlebot3_gazebo turtlebot3_house.launch.py x_pose:=-2.0 y_pose:=1.0
   ```

2. **Terminal 2 — Launch Nav2 + AMCL + RViz2 with the Saved Map:**
   ```bash
   source /opt/ros/jazzy/setup.bash
   source ~/turtlebot3_simulation-/install/setup.bash
   export TURTLEBOT3_MODEL=burger
   ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True map:=$HOME/turtlebot3_simulation-/maps/my_map.yaml
   ```

3. **Localize & Navigate in RViz2:**
   * Click **`2D Pose Estimate`** on the top toolbar, click the robot's position inside the room on the map, and drag to match its orientation until the red LiDAR scan aligns with the black walls.
   * Click **`Nav2 Goal`**, click any destination room on the map, and drag to set the final heading.
   * Nav2 computes the global and local costmaps, plans a collision-free path through doorways and around obstacles, and autonomously navigates to the goal (`Feedback: reached`).

---

## Repository Structure

```text
turtlebot3_simulation-/
├── src/
│   ├── turtlebot3/              # Core TurtleBot3 ROS 2 packages (Nav2, Cartographer, Teleop, Description)
│   ├── turtlebot3_msgs/         # TurtleBot3 message & service definitions
│   └── turtlebot3_simulations/  # Gazebo Harmonic worlds and robot models
├── maps/
│   ├── my_map.pgm               # Saved occupancy grid map of turtlebot3_house
│   └── my_map.yaml              # Map metadata and resolution
├── docs/                        # SLAM & Navigation demonstration screenshots
├── setup.sh                     # Automated ROS 2 Jazzy dependency installation and workspace build script
└── README.md                    # Project documentation
```

---

## Demo & Results

### Full Simulation Video (8 min)
> **[Watch the Full Demo Video](PASTE_YOUR_VIDEO_LINK_HERE)**

### Screenshots

![SLAM & Navigation Screenshot 1](docs/Screenshot%202026-12-03%20033715.jpg)

![SLAM & Navigation Screenshot 2](docs/Screenshot%202026-12-03%20033737.jpg)

![SLAM & Navigation Screenshot 3](docs/Screenshot%202026-12-03%20034632.jpg)
