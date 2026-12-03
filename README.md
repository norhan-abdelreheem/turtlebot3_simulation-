# TurtleBot3 Gazebo Simulation: SLAM & Autonomous Navigation (ROS 2 Jazzy)

[![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-blue.svg)](https://docs.ros.org/en/jazzy/)
[![Gazebo](https://img.shields.io/badge/Simulator-Gazebo%20Harmonic-orange.svg)](https://gazebosim.org/)
[![Robot](https://img.shields.io/badge/Robot-TurtleBot3%20Burger-green.svg)](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)

## Project Overview
This repository integrates an end-to-end **Autonomous Mobile Robot** simulation project using **TurtleBot3 Burger** inside the `turtlebot3_house` **Gazebo Harmonic** environment on **ROS 2 Jazzy**.

The integrated pipeline covers:
1. **Environment & Robot Setup:** ROS 2 Jazzy, Gazebo Harmonic, and TurtleBot3 Burger in `turtlebot3_house`.
2. **Robot Control & Sensor Verification:** Teleoperation and the custom `robot_control_sensors` package for `/scan`, `/odom`, `/imu`, TF checks, and directional obstacle detection.
3. **SLAM & Mapping:** Building an occupancy grid map of `turtlebot3_house` and saving it via `nav2_map_server` (`maps/my_map.pgm` & `maps/my_map.yaml`).
4. **Autonomous Navigation (Nav2):** Localizing with **AMCL** on the saved map and autonomously navigating to target goal locations while avoiding obstacles.
5. **Integration & Testing:** Clean build reproducibility (`setup.sh`), unified launch instructions, and multi-goal end-to-end validation.

---

## Prerequisites & Setup

* **OS:** Ubuntu 24.04 / 24.10
* **ROS 2 Distribution:** ROS 2 Jazzy Jalisco
* **Simulator:** Gazebo Harmonic (`ros-jazzy-ros-gz`)
* **SLAM & Navigation:** `ros-jazzy-navigation2`, `ros-jazzy-nav2-bringup`, `ros-jazzy-cartographer-ros`, `ros-jazzy-slam-toolbox`

### Installation & Clean Build

1. **Clone the repository:**
   ```bash
   git clone https://github.com/norhan-abdelreheem/turtlebot3_simulation-.git
   cd turtlebot3_simulation-
   ```

2. **Install dependencies and build the workspace:**
   ```bash
   chmod +x setup.sh
   ./setup.sh
   source ~/.bashrc
   ```

---

## Reproducible Startup Sequence

### Phase 1: Simulation & Sensor Verification

1. **Terminal 1 — Launch Gazebo (`turtlebot3_house`):**
   ```bash
   source /opt/ros/jazzy/setup.bash
   source ~/turtlebot3_simulation-/install/setup.bash
   export TURTLEBOT3_MODEL=burger
   ros2 launch turtlebot3_gazebo turtlebot3_house.launch.py
   ```

2. **Optional — Verify Sensors & Obstacle Detection (`robot_control_sensors`):**
   *(Full details in [src/robot_control_sensors/README.md](src/robot_control_sensors/README.md))*
   ```bash
   # Live LiDAR, Odometry & IMU monitoring
   ros2 run robot_control_sensors sensor_monitor

   # 4-direction obstacle warnings (< 0.30 m)
   ros2 run robot_control_sensors obstacle_detector

   # Automatic forward motion with front obstacle stop latch
   ros2 run robot_control_sensors auto_controller
   ros2 param set /auto_controller enable_motion true
   ```
   > **Note:** Stop `auto_controller` and `teleop_keyboard` before launching Nav2 to avoid conflicting `/cmd_vel` publishers.

---

### Phase 2: Environment Mapping (SLAM)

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
   Generates `maps/my_map.pgm` and `maps/my_map.yaml`.

5. Close all terminals (`Ctrl + C`) before proceeding to Phase 3.

---

### Phase 3: Autonomous Navigation (Nav2)

1. **Terminal 1 — Launch Gazebo (spawn inside the main house corridor):**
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
   * Click **`2D Pose Estimate`**, click the robot's position inside the room on the map, and drag to match its orientation until the red LiDAR points align with the black walls.
   * Click **`Nav2 Goal`**, click any target room on the map, and drag to specify the final orientation.
   * Nav2 computes the global and local costmaps, plans a collision-free path through doorways and around obstacles, and autonomously reaches the goal (`Feedback: reached`).

---

## Integration & Goal Testing Results

End-to-end integration tests were verified on a clean build of `main` using `maps/my_map.yaml` inside `turtlebot3_house` (`x_pose:=-2.0 y_pose:=1.0`):

| Test # | Target Location | Obstacles Encountered | Outcome | Notes |
| :---: | :--- | :--- | :---: | :--- |
| **Goal 1** | Upper-left dining room | Doorway & 4 table legs | **Passed (`reached`)** | Smooth global & local replanning around table legs |
| **Goal 2** | Middle corridor room | Narrow doorway & interior walls | **Passed (`reached`)** | Accurate AMCL alignment and zero wall collisions |
| **Goal 3** | Far right room | Multiple doorways & furniture | **Passed (`reached`)** | Verified full cross-house autonomous navigation |

### Key Integration Fixes Verified
* **Reproducible build (`setup.sh`):** Sourced `/opt/ros/jazzy/setup.bash` prior to `colcon build` and added `ros-jazzy-ament-cmake`, `ros-jazzy-cartographer-ros`, and `ros-jazzy-dynamixel-sdk`.
* **Clear spawn pose:** Passed `x_pose:=-2.0 y_pose:=1.0` to `turtlebot3_house.launch.py` so the robot spawns in clear free space inside the house with unobstructed access to all rooms.

---

## Team Work Allocation

| Member | Responsibility |
| :---: | :--- |
| **Member 01** | Robot & Environment Setup (ROS 2 Jazzy, Gazebo Harmonic, TurtleBot3 Burger, `turtlebot3_house`) |
| **Member 02** | Robot Control & Sensors (`robot_control_sensors`: Teleop, LiDAR `/scan`, `/odom`, TF, Obstacle Detector) |
| **Member 03** | SLAM & Mapping (Cartographer / SLAM Toolbox, `maps/my_map.pgm` & `maps/my_map.yaml`) |
| **Member 04** | Autonomous Navigation (Nav2 Stack, AMCL Localization, Global/Local Planners & Costmaps) |
| **Member 05** | Integration, End-to-End Testing, Three Goal Tests, Repository Unification & Final Documentation |

---

## Repository Structure

```text
turtlebot3_simulation-/
├── src/
│   ├── robot_control_sensors/   # Custom sensor monitor, obstacle detector & auto-controller package
│   ├── turtlebot3/              # Core TurtleBot3 ROS 2 packages (Nav2, Cartographer, Teleop, Description)
│   ├── turtlebot3_msgs/         # TurtleBot3 message & service definitions
│   └── turtlebot3_simulations/  # Gazebo Harmonic worlds and robot models
├── maps/
│   ├── my_map.pgm               # Saved occupancy grid map of turtlebot3_house
│   └── my_map.yaml              # Map metadata and resolution
├── docs/                        # SLAM & Navigation demonstration screenshots
├── setup.sh                     # Automated ROS 2 Jazzy dependency installation and workspace build script
└── README.md                    # Unified project documentation
```

---

## Demo & Results

### Full Simulation Video (8 min)
> **[Watch the Full Demo Video](PASTE_YOUR_VIDEO_LINK_HERE)**

### Screenshots

![SLAM & Navigation Screenshot 1](docs/Screenshot%202026-12-03%20033715.jpg)

![SLAM & Navigation Screenshot 2](docs/Screenshot%202026-12-03%20033737.jpg)

![SLAM & Navigation Screenshot 3](docs/Screenshot%202026-12-03%20034632.jpg)
