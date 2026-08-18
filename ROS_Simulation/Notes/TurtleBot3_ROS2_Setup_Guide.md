# TurtleBot3 ROS2 Simulation Setup Guide

> **Project:** Robocon 2026-27 — LiDAR mapping + autonomous navigation (simulation first, then deploy to Jetson Orin Nano / Raspberry Pi 5)
> **Stack:** ROS 2 Humble + Gazebo (Classic) + Cartographer + Nav2, all inside Docker on Fedora host
> **Last verified:** 2026-08-19

![[ROS_Simulation/assets/gazebo_simulation.png]]

---

## 1. Architecture Overview

- **Host:** Fedora, X11 forwarding via `xhost`
- **Docker:** image `ros2-humble-gazebo:latest`, running container `turtlebot3_sim`
- **Robot model:** TurtleBot3 **burger** (LiDAR: LDS-02)
- **Flow:** Gazebo world → `/scan` LiDAR + `/odom` odometry → Cartographer (SLAM/map) → Nav2 (autonomous navigation)

> ⚠️ **CRITICAL RULE:** Never use `docker run` for this setup again. Always use `docker exec` to open new terminals inside the *same* container. Running a new container from the base image will **lose** all TurtleBot3 packages.

---

## 2. Container Management (Host commands)

```bash
# List containers / check status
docker ps -a --filter name=turtlebot3_sim --format "table {{.Names}}\t{{.Status}}\t{{.Image}}"

# Start the existing container (only if stopped)
docker start turtlebot3_sim

# Attach a new interactive terminal to the SAME container
docker exec -it turtlebot3_sim bash -l

# Save the container state into a new image (run at the end, on host)
docker commit turtlebot3_sim turtlebot3_sim:latest
```

**How I verified packages were installed** (avoids the "package not found" trap):
```bash
docker exec turtlebot3_sim bash -lc \
  'source /opt/ros/humble/setup.bash && \
   ros2 pkg prefix turtlebot3_gazebo && \
   ros2 pkg prefix turtlebot3_cartographer && \
   ros2 pkg prefix turtlebot3_navigation2'
```

---

## 3. Environment Setup (one-time, inside container)

Created `/etc/profile.d/tb3.sh` so every `bash -l` auto-loads the environment:

```bash
cat > /etc/profile.d/tb3.sh <<'EOF'
source /opt/ros/humble/setup.bash
export TURTLEBOT3_MODEL=burger
export LIBGL_ALWAYS_SOFTWARE=1
export MESA_GL_VERSION_OVERRIDE=3.3
EOF
chmod +x /etc/profile.d/tb3.sh
```

> `LIBGL_ALWAYS_SOFTWARE=1` + `MESA_GL_VERSION_OVERRIDE=3.3` = **software rendering** to avoid GPU/graphics crashes in the container.

---

## 4. Launch the Simulation

```bash
# Inside container (interactive)
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

**Detached/background version** (used here so it runs headless while I debug):
```bash
docker exec -d turtlebot3_sim bash -lc \
  'ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py > /root/gazebo_launch.log 2>&1'
```

- `gzserver` = headless physics/world simulation (always needed)
- `gzclient` = the GUI window (optional, for visualization)

---

## 5. Verify LiDAR (`/scan`)

```bash
ros2 topic echo /scan --once --field ranges
```

Successful output = an array of distance readings (walls ~0.5–3.3 m), e.g.:
```
array('f', [inf, inf, ..., 3.07, 2.03, 1.99, ...])
```
`inf` = no obstacle in that ray; numbers = distance to obstacle in meters.

**Diagnostics / inventory:**
```bash
ros2 topic list | grep scan       # confirm topic exists
ros2 topic hz /scan               # publish rate (~10 Hz for LDS-02)
```

---

## 6. Drive the Robot (Teleop)

```bash
# Interactive (needs a real keyboard terminal — run on host)
docker exec -it turtlebot3_sim bash -l
ros2 run turtlebot3_teleop teleop_keyboard
```
Keys: `w/a/s/d` drive, `q/e` rotate, `space` stop.

**Non-interactive drive test** (to confirm control works without a keyboard):
```bash
timeout 4 ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.2}, angular: {z: 0.0}}"
ros2 topic echo /odom --once --field pose.pose.position
```
Verified result: robot moved from spawn to `(-1.51, -0.50)` → drive control works.

---

## 7. SLAM Mapping (Cartographer)

```bash
# Terminal 2 (while robot is parked, before driving)
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True
```

**Workflow:**
1. Park the robot, start Cartographer → map origin syncs with initial scan
2. Drive the full world perimeter (1–2 min) to build coverage
3. Let Cartographer keep running

**Save the map to a file:**
```bash
ros2 run nav2_map_server map_saver_cli -f /root/map
```
Produces `/root/map.pgm` (image) + `/root/map.yaml` (metadata).

> The `.yaml` is required by Nav2. Copy both files out of the container with `docker cp` if you want them on the host.

---

## 8. Autonomous Navigation (Nav2)

```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py \
  use_sim_time:=True map:=/root/map.yaml
```

Use RViz (opens with Nav2) to set a **2D Nav Goal** on the map and watch the robot plan + navigate autonomously.

---

## 9. GUI / X11 Troubleshooting

**Symptom:** `[ERROR] [gzclient-2]: process has died` / `Authorization required, but no authorization protocol specified`

**Root cause:** host X server had access control enabled with no authorized local users (earlier `xhost +local:root` had not taken effect).

**Fix (on host):**
```bash
xhost +local:root      # authorize local root user
xhost +local:          # authorize all local users
```

**Relaunch just the GUI** (server was still fine):
```bash
docker exec -d turtlebot3_sim bash -lc 'gzclient > /root/gzclient.log 2>&1'
```

**Verification commands:**
```bash
xhost                                  # show access-control list on host
ls -la /tmp/.X11-unix/                 # X sockets (must show X0/X1) inside container
pgrep -a gzclient                      # confirm GUI process alive
```

**Screenshot tool used (ImageMagick 7, host):**
```bash
DISPLAY=:0 magick x:root /path/out.png
```

---

## 10. Common Pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| `package 'turtlebot3_gazebo' not found` | Started a *new* container with `docker run` | Stop, `docker start` + `docker exec` into `turtlebot3_sim` |
| `gzclient` crashes / auth error | X access control / missing auth | `xhost +local:` on host, relaunch `gzclient` |
| GL/graphics crashes | container GPU issues | `LIBGL_ALWAYS_SOFTWARE=1`, `MESA_GL_VERSION_OVERRIDE=3.3` |
| `/scan` empty / `inf` everywhere | robot not spawned / world not loaded | check `gazebo_launch.log`, confirm `burger` spawned |

---

## 11. Deployment Path (next phase)

The same ROS packages run on real hardware (Jetson Orin Nano / Raspberry Pi 5):
- Use the **saved map** directly for Nav2
- Swap Gazebo simulated topics for real sensor drivers (LDS-02 driver, odom from encoder/IMU)
- No code changes needed at the ROS package level — only bring-up/driver layer

---

## Command Cheat-Sheet (copy-paste)

```bash
# HOST
xhost +local:
docker start turtlebot3_sim
docker exec -it turtlebot3_sim bash -l
docker commit turtlebot3_sim turtlebot3_sim:latest

# CONTAINER
source /opt/ros/humble/setup.bash
export TURTLEBOT3_MODEL=burger
export LIBGL_ALWAYS_SOFTWARE=1
export MESA_GL_VERSION_OVERRIDE=3.3

ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
ros2 topic echo /scan --once --field ranges
ros2 run turtlebot3_teleop teleop_keyboard
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True
ros2 run nav2_map_server map_saver_cli -f /root/map
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True map:=/root/map.yaml
```
