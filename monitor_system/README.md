# AutoDRRT ROS 2 Monitor System

Lightweight ROS 2 monitoring packages developed for AutoDRRT to publish node health and system hardware telemetry to `/diagnostics`:

- **`node_state_monitor`**: Monitors online/offline status of configured ROS 2 nodes.
- **`autodrrt_system_monitor`**: Monitors CPU, GPU, memory, and network status (renamed from `system_monitor` to avoid package name collision with Autoware's `autodrrt_application/system/system_monitor`).

> **Note on `topic_state_monitor`**: The upstream Tier IV `topic_state_monitor` package is already provided in `IEIAuto/autodrrt_application` (`system/topic_state_monitor`) and has been deduplicated from this directory.

## Build

These packages can be built directly alongside `autodrrt_application` inside the main `colcon` workspace, or standalone:

```bash
colcon build --packages-select node_state_monitor autodrrt_system_monitor --symlink-install
```

## Usage

```bash
# 1. Node State Monitor
ros2 launch node_state_monitor node_monitor.launch.xml

# 2. System Resource Monitor
ros2 launch autodrrt_system_monitor system_monitor.launch.xml network_card_id:=eth0
```
