# AutoDRRT System (`autodrrt_system`)

System-layer capabilities for **AutoDRRT 4.0** across x86_64, NVIDIA Jetson Orin/Thor, and Horizon Journey 6 (J6) platforms: distributed & fault-tolerant ROS 2 (`ros2_opt`), system health monitoring, and time synchronization.

## Repository Layout

```text
autodrrt_system/
├── ros2_opt/                     # Merged distributed computing + fault-tolerant ROS 2 / DDS stack
│   ├── distributed_compute/      # Multi-SoC heterogeneous distributed launch & parallel execution
│   ├── fmt-8.0.0/                # Bundled fmt dependency
│   └── src/                      # Patched ROS 2 / Fast-DDS / CycloneDDS source tree
├── monitor_system/               # ROS 2 diagnostic monitors: node_state_monitor, autodrrt_system_monitor
├── time_sync/                    # Cross-platform PTP / gPTP / PPS time synchronization configs & scripts
└── .github/
    └── CODEOWNERS                # * @IEIAuto/maintainers
```

## Notes on Colcon Workspace Isolation

- `ros2_opt/` includes a `COLCON_IGNORE` marker so importing `autodrrt_system` via `AutoDRRT/repos/common.repos` does not conflict with standard `colcon build` in an Autoware workspace.
- `monitor_system/` (`node_state_monitor`, `autodrrt_system_monitor`) has no package-name conflicts with Autoware and can be built directly in the workspace.

## Maintainer Team

Owned by `@IEIAuto/maintainers` (see [`.github/CODEOWNERS`](.github/CODEOWNERS)). All changes must be submitted via feature branches and Pull Requests.
