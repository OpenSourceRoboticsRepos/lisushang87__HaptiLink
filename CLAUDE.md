# CLAUDE.md

## What this is

HaptiLink (IROS 2026, "HaptiLink: One Glove, Two Roles - Low-Cost Shared Tactile
Sensing for Contact-Rich Robot Learning"): the human-demonstration capture side
of the system. Two hand-mounted hexagonal prisms carrying ArUco tags
(DICT_4X4_250, IDs 0-5 and 6-11) are tracked by an RGB(-D) camera, STM32F103C8
sensor gloves stream 22 raw ADC channels at 20-1000 Hz over a binary UART
protocol with a 4-timestamp clock synchronisation, and a ROS 2 recorder stores
time-stamped episodes that can be resampled to a fixed grid / exported to
LeRobot. It does not command a robot. Pure Python (system ROS 2 Humble Python)
plus C firmware; no neural networks in this repository.

## Layout

- `tracking/` - prism detection and pose (`pose.py` PoseEstimator: per-tag
  `solvePnP`, centre = tag + offset along tag z, quaternion averaging),
  One Euro filters, `processor.py` (ROS-free pipeline), `ros_node.py`
  (subscribes the shared colour image + CameraInfo, publishes
  `/tracking/hex_prism_{1,2}/pose`, TF `hand_1/2`, RViz markers),
  `usb_camera.py` (plain V4L2 camera publisher).
- `glove/` - `protocol.py` (frames: AA55, version, type, payload, CRC-CCITT;
  64-byte control and 128-byte 22-channel samples), `clock.py` (affine
  board->host clock fit), `record.py` (serial logger, optional `--ros` publish
  on `/glove/<hand>/sample`), `align.py` (per-channel interpolation at image
  stamps), `report.py`.
- `collection/` - `record.py` (`/human_recorder/start|stop|discard` episode
  services), `dataset.py` (`aligned_frames`, 30 Hz grid), `review.py`,
  `export.py` (LeRobot, separate venv), `coordinates.py` (teleop pose API).
- `rtabmap/` - shared RealSense launch (`shared_camera.launch.py`), RTAB-Map
  localization, RViz configs. Config in `rtabmap/config.yaml`; tracking config
  in `config.yaml`.
- `STM32/` - firmware (`src/USER/main.c`, `glove_protocol.h`,
  `glove_config.h`), Linux GCC build (`build_linux.bash`, `src/Makefile`,
  `src/linux/verify_firmware.py`), Keil project, PCB files, HC-05 helper.
- `tools/`, `calibration/`, `aruco_tags/`, `3Dprint/` - config check, tag and
  ChArUco generation, printable sheets, STL parts.

## Build / run (native, as upstream)

Ubuntu 22.04 + ROS 2 Humble, system `/usr/bin/python3`:
`python3 -B -m tools.check_config`, `bash STM32/build_linux.bash PROFILE=100`,
`bash start_tracking.bash` (needs a RealSense), `python3 -B -m glove.record
--port /dev/ttyUSB0 --hand left --baud 921600 --ros --output f.jsonl`,
`bash start_collection.bash`.

## Docker (replication)

- `Dockerfile` (root): `ros:humble-ros-base-jammy` + python3-opencv 4.5.4
  (with `cv2.aruco`), cv_bridge, message_filters, tf2, arm-none-eabi-gcc 10.3.
  RealSense, RTAB-Map and RViz are not installed. Non-root user `haptilink`.
- `docker/demo/run_demo.sh` (default CMD): config check, tag generation,
  four firmware builds verified by the repo's `verify_firmware.py`, offline
  tracking accuracy (`check_tracking.py`), and the full ROS 2 pipeline
  (`pipeline_demo.py`): synthetic camera (`synthetic_scene.py`, two rendered
  prisms with ground truth) -> `tracking.ros_node`; two `glove_emulator`
  processes (C, built against the firmware's `glove_protocol.h`, on ptys,
  board clock +40 ppm) -> `glove.record --ros`; `collection.record` episode
  -> `collection.dataset.aligned_frames`, compared with ground truth.
  Ends with `[demo] RESULT: PASS|FAIL`; outputs under `$DEMO_OUT` (default a
  temp dir).

```
docker build -t osrr/lisushang87__haptilink:demo .
docker run --rm -e ROS_DOMAIN_ID=65 osrr/lisushang87__haptilink:demo
```

CPU only (add `-e NVIDIA_VISIBLE_DEVICES=void` on nvidia-default hosts). ~1.5 min.
