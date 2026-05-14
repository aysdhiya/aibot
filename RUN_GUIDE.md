# SGP — Step-by-Step Run Guide (Robot + Laptop)

Panduan ringkas untuk run See-Grab-Place workspace di robot (Raspberry Pi) dan laptop (host machine untuk teleop / RViz / browser GUI).

---

## A. Keperluan Laptop

**Ya, perlu Ubuntu 22.04** (untuk teleop + RViz + visualisasi ROS 2 yang penuh integrasi). Boleh juga:

| OS Laptop                  | Boleh? | Apa yang dapat dibuat                                    |
|----------------------------|--------|----------------------------------------------------------|
| **Ubuntu 22.04 + ROS 2 Humble** | ✅ Recommended | Semua: teleop_keyboard, RViz2, ros2 topic/service, browser GUI |
| Ubuntu 22.04 (tanpa ROS)   | ⚠️ Limited | Browser GUI sahaja (http://tb3.local:8080)              |
| Windows / macOS            | ⚠️ Limited | Browser GUI sahaja, atau pakai WSL2 Ubuntu 22.04 + ROS 2 |
| Ubuntu 20.04 / 24.04       | ❌ | Salah versi ROS (Foxy EOL / Jazzy tak match Humble)       |

**Specs minimum laptop**: WiFi (sama subnet dgn robot), 4 GB RAM, browser moden (Chrome/Firefox).

---

## B. Setup Sekali Sahaja (One-Time)

### B.1 Pada Robot (Raspberry Pi)

ROS 2 Humble + workspace **dah dipasang** (siap di `~/see_grab/sgp_ws`). Jika fresh Pi, ikut `docs/setup_guide.md`. Tambah ke `~/.bashrc`:

```bash
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
echo 'source ~/see_grab/sgp_ws/install/setup.bash' >> ~/.bashrc
echo 'export TURTLEBOT3_MODEL=burger' >> ~/.bashrc
echo 'export ROS_DOMAIN_ID=30' >> ~/.bashrc
source ~/.bashrc
```

Pastikan user dalam group `dialout` (akses OpenCR `/dev/ttyACM0`):
```bash
sudo usermod -a -G dialout $USER && newgrp dialout
```

### B.2 Pada Laptop (Ubuntu 22.04)

```bash
# Install ROS 2 Humble (ikut langkah sama macam Pi)
sudo apt install -y ros-humble-desktop ros-humble-turtlebot3 ros-humble-turtlebot3-teleop

# bashrc
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
echo 'export TURTLEBOT3_MODEL=burger'   >> ~/.bashrc
echo 'export ROS_DOMAIN_ID=30'           >> ~/.bashrc
source ~/.bashrc
```

**Penting**: `ROS_DOMAIN_ID` di laptop **mesti sama** dengan robot (default `30`). Kalau tak sama, laptop takkan nampak topics robot.

### B.3 Network

Robot dan laptop **mesti sama subnet WiFi**. Test dari laptop:
```bash
ping tb3.local                       # atau IP robot
ros2 topic list                      # patut nampak /scan, /odom, /cmd_vel
```

---

## C. Workflow Harian — 3 Mod

### Mod 1: 🗺️ MAPPING (buat map field, sekali sahaja sebelum kompetisi)

**Robot (terminal SSH ke robot):**
```bash
ros2 launch sgp_bringup mapping.launch.py
```

**Laptop (terminal 1 — drive robot):**
```bash
ros2 run turtlebot3_teleop teleop_keyboard
# Tekan w/a/s/d untuk gerak; pandu perlahan keliling field
```

**Laptop (terminal 2 — tengok map):**
```bash
rviz2
# Add display: Map (topic: /map), LaserScan (/scan), TF
```

**Bila map dah lengkap, di robot:**
```bash
mkdir -p ~/see_grab/sgp_ws/src/sgp_bringup/maps
ros2 run nav2_map_server map_saver_cli -f ~/see_grab/sgp_ws/src/sgp_bringup/maps/field
cd ~/see_grab/sgp_ws && colcon build --symlink-install --packages-select sgp_bringup
```

Tekan `Ctrl+C` di kedua-dua terminal robot dan teleop laptop.

---

### Mod 2: 🛠️ TUNING (set HSV warna, waypoints, fork poses)

**Robot:**
```bash
ros2 launch sgp_bringup tuning.launch.py
```

**Laptop (browser sahaja, tak perlu ROS):**
```
http://tb3.local:8080
```

Di GUI:
1. Tab **HSV**: pegang kad warna depan camera, klik *Run scan test*, sahkan confidence ≥ 0.7.
2. Tab **Fork**: klik butang `low` / `carry` / `place_low` / `stow`, sahkan ketinggian betul.
3. Tab **Waypoints**: edit x/y/yaw. Save → file `config/waypoints.yaml` dikemaskini.
4. Selesai tuning: `Ctrl+C` di robot, build semula:
   ```bash
   cd ~/see_grab/sgp_ws && colcon build --symlink-install --packages-select sgp_bringup
   ```

---

### Mod 3: 🏁 COMPETITION (mod official, GUI lock)

**Sebelum start**: pastikan map dah disimpan (Mod 1) dan tuning dah complete (Mod 2).

**Robot (1 terminal sahaja):**
```bash
ros2 launch sgp_bringup competition.launch.py \
    map:=$(ros2 pkg prefix sgp_bringup)/share/sgp_bringup/maps/field.yaml
```

**Laptop (browser):**
```
http://tb3.local:8080
```

1. Letak robot di `START_SCAN_POSE`.
2. Klik **ARM SYSTEM** di GUI (latch competition lock — tak boleh undo selain restart).
3. Bawa laptop ke spectator table.
4. Bila referee bagi signal, **jangan sentuh apa-apa**. Robot auto-advance bila camera nampak warna stable.
5. GUI jadi read-only sehingga trial habis.

⚠️ **Jangan launch teleop / mapping serentak dengan competition** — `safety_lock` node block semua publisher lain ke `/cmd_vel`.

---

## D. Quick Cheat Sheet — Command Mana di Mana

| Tugas                      | Robot (SSH) | Laptop                    |
|----------------------------|-------------|---------------------------|
| Bringup TB3                | ✅ (auto via launch) | ❌                |
| SLAM mapping               | ✅          | ❌                        |
| Teleop keyboard            | ❌          | ✅                        |
| RViz visualization         | ❌ (no GUI) | ✅                        |
| Web GUI server             | ✅ (auto)   | ❌                        |
| Web GUI browser            | ❌          | ✅ (Chrome/Firefox)       |
| Save map                   | ✅          | ❌                        |
| `ros2 topic list/echo`     | ✅          | ✅ (kalau ROS dipasang)   |

---

## E. Troubleshooting Cepat

| Masalah                                       | Cuba ini                                                 |
|-----------------------------------------------|----------------------------------------------------------|
| `/dev/ttyACM0` tak ada                        | Cek USB OpenCR; `sudo usermod -a -G dialout $USER`       |
| `/scan` senyap                                | Cek LiDAR power + `/dev/ttyUSB0` exists                  |
| Laptop tak nampak topic robot                 | Sahkan `ROS_DOMAIN_ID=30` di kedua-dua + sama subnet WiFi |
| Browser tak buka `tb3.local:8080`             | Pakai IP robot: `ip a` di robot, browse `http://<IP>:8080` |
| Servo tak gerak                               | `i2cdetect -y 1` patut tunjuk `0x40`                     |
| Build fail                                    | `rosdep install --from-paths src --ignore-src -r -y`     |
| Lock-up (lock-frontend held)                  | Tunggu `unattended-upgrades` habis, atau reboot          |

Detail lanjut: `docs/troubleshooting.md`, `docs/setup_guide.md`, `docs/competition_runbook.md`.
