# AutoDRRT System (`autodrrt_system`)

[English](README.md) | [简体中文](README.zh-CN.md)

System-layer operational capabilities for **AutoDRRT 4.0** across x86_64, NVIDIA Jetson Orin/Thor, and Horizon Journey 6 (J6) platforms: ROS 2 node/resource health monitoring and cross-platform time synchronization.

> Note: The distributed & fault-tolerant ROS 2 / DDS stack (`ros2_opt`, including `src/distributed_compute`) is maintained in [`IEIAuto/autodrrt_middleware`](https://github.com/IEIAuto/autodrrt_middleware).

## Repository Layout

```text
autodrrt_system/
├── monitor_system/               # ROS 2 diagnostic monitors: node_state_monitor, autodrrt_system_monitor
├── time_sync/                    # Cross-platform PTP / gPTP / PPS time synchronization configs & scripts
└── .github/
    └── CODEOWNERS                # * @IEIAuto/maintainers
```

## Quick Start

```bash
# Build diagnostic monitor packages directly in your ROS 2 Humble workspace
source /opt/ros/humble/setup.bash
colcon build --base-paths monitor_system --symlink-install
source install/setup.bash

ros2 launch node_state_monitor node_monitor.launch.xml
ros2 launch autodrrt_system_monitor system_monitor.launch.xml network_card_id:=eth0
```

`monitor_system/` (`node_state_monitor`, `autodrrt_system_monitor`) has no package-name conflicts with Autoware and can be built directly alongside `autodrrt_middleware/autoware_opt`.

## Maintainer Team

Owned by `@IEIAuto/maintainers` (see [`.github/CODEOWNERS`](.github/CODEOWNERS)). All changes must be submitted via feature branches and Pull Requests.
