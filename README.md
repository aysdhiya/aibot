# sgp_ws -- See-Grab-Place 2026 ROS 2 workspace

ROS 2 Humble workspace for the AiBOT See-Grab-Place Challenge 2026,
built around the TurtleBot3 Burger.

> **Active size envelope: 281 (L) x 306 (W) x 300 (H) mm**, per the
> official Version 2.0 rulebook
> (`AiBOT See-Grab-Place Challenge 2026 - latest 24.2.2026(2).pdf`).
> Bring a printed copy of the latest Version 2.0 rulebook to
> Robot Inspection.

## Packages

| Package          | Purpose                                                    |
|------------------|------------------------------------------------------------|
| `sgp_bringup`    | Launch files, YAML configs, scripts, maps                  |
| `sgp_task_manager` | Mission FSM, score strategy, recovery, safety lock       |
| `sgp_vision`     | OpenCV HSV color scanner + lightweight detectors           |
| `sgp_navigation` | Waypoint executor + narrow-space controller + helpers      |
| `sgp_manipulator`| 1-DOF lift + servo gripper controller and sequences        |
| `sgp_web_gui`    | FastAPI + static SPA, competition read-only lock           |

## Build (on the robot)

```bash
sudo apt install ros-humble-turtlebot3* ros-humble-nav2-bringup \
                 ros-humble-slam-toolbox python3-opencv python3-pip
pip3 install fastapi uvicorn pyyaml
# Optional, for real servos on the Pi:
pip3 install adafruit-blinka adafruit-circuitpython-pca9685

cd ~/sgp_ws
colcon build --symlink-install
source install/setup.bash
```

## Day-of-competition workflow

1. **Power up** the robot. Verify Wi-Fi.
2. **Build the field map** (only if not already saved):
   ```bash
   ros2 launch sgp_bringup mapping.launch.py
   # In another terminal: drive with teleop
   ros2 run turtlebot3_teleop teleop_keyboard
   # When done:
   ros2 run nav2_map_server map_saver_cli -f \
       src/sgp_bringup/maps/field
   ```
3. **Tuning**:
   ```bash
   ros2 launch sgp_bringup tuning.launch.py
   # Open http://<robot-ip>:8080 to tune HSV / waypoints / arm.
   ```
4. **Competition**:
   ```bash
   ros2 launch sgp_bringup competition.launch.py \
       map:=$(ros2 pkg prefix sgp_bringup)/share/sgp_bringup/maps/field.yaml
   ```
   - Open the GUI, click **ARM SYSTEM** (this latches `competition_lock`).
   - Place the robot at `START_SCAN_POSE`. PCs to spectator table.
   - On referee start, **do nothing** -- the robot is in
     `ARMED_WAIT_FOR_REFEREE` and auto-advances when the camera sees a
     stable colour card. There is no manual start button in official
     mode.
   - Do not touch the robot or the GUI until the trial ends.

## Topics & services

See `docs/system_architecture.md` for the full graph and lock model.

## Repo layout

```
sgp_ws/
  src/
    sgp_bringup/
      config/  *.yaml          # tunables (waypoints, hsv, servo, nav2, rules)
      launch/  *.launch.py     # mapping / tuning / competition
      scripts/ start_*.sh
    sgp_task_manager/sgp_task_manager/
      mission_state_machine.py recovery_manager.py
      safety_lock.py            score_strategy.py
    sgp_vision/sgp_vision/
      color_scanner.py u_shape_detector.py room_marker_detector.py
    sgp_navigation/sgp_navigation/
      waypoint_executor.py narrow_space_controller.py
      docking_align_controller.py localization_helper.py
    sgp_manipulator/sgp_manipulator/
      arm_gripper_controller.py     # single-servo passive fork lift
      servo_driver.py
    sgp_web_gui/
      sgp_web_gui/web_server.py sgp_web_gui/ros_api.py
      web/index.html web/app.js web/style.css
```

## Notes on safety lock

Three independent layers prevent any laptop-side influence after start:

- **Web server**: every tuning endpoint depends on `require_unlocked()`,
  returning HTTP 423 once `competition_lock` is True.
- **ROS service guards**: e.g. `/sgp/manipulator/test` refuses calls
  when locked even if reached directly.
- **cmd_vel mux** (`safety_lock` node): the driver subscribes to
  `/cmd_vel`, and only `safety_lock` publishes there, forwarding from
  `/cmd_vel_fsm` (the FSM/Nav2 path). No other publisher reaches the
  driver.

The competition launch file does **not** include teleop / joystick /
RViz / mock_drive; arming the system is one button, started in PREP
state, and cannot be reversed except by re-entering PREP_TUNING.
