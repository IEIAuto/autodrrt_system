# AutoDRRT System (`autodrrt_system`)

System-layer capabilities for **AutoDRRT 4.0** across x86_64, NVIDIA Jetson Orin/Thor, and Horizon Journey 6 (J6) platforms: multi-SoC distributed computing, fault-tolerant ROS 2 / DDS communication, system health monitoring, and time synchronization.

## Repository Layout

```text
autodrrt_system/
├── distributed_compute/      # Multi-SoC heterogeneous distributed launch & parallel execution (from autodrrt.computing/distribute)
├── fault_tolerance/
│   └── ros2_opt/             # Patched ROS 2 / Fast-DDS / CycloneDDS stack for fault-tolerant communication (from autodrrt.core/ros2_opt)
├── monitor_system/           # ROS 2 diagnostic monitors: node_state_monitor, autodrrt_system_monitor
├── time_sync/                # Cross-platform PTP / gPTP / PPS time synchronization configs & scripts
└── .github/
    └── CODEOWNERS            # * @IEIAuto/maintainers
```

## Notes on Colcon Workspace Isolation

- `distributed_compute/` and `fault_tolerance/ros2_opt/` include `COLCON_IGNORE` markers so importing `autodrrt_system` via `AutoDRRT/repos/common.repos` does not conflict with standard `colcon build` in an Autoware workspace.
- `monitor_system/` (`node_state_monitor`, `autodrrt_system_monitor`) has no package-name conflicts with Autoware and can be built directly in the workspace.
- Build each sub-workspace explicitly when deploying distributed execution, fault-tolerant ROS 2, or standalone monitoring.

## Maintainer Team

Owned by `@IEIAuto/maintainers` (see [`.github/CODEOWNERS`](.github/CODEOWNERS)). All changes must be submitted via feature branches and Pull Requests.
