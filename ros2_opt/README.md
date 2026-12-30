# `ros2_opt` — Distributed & Fault-Tolerant ROS 2 Stack

This directory consolidates AutoDRRT's **distributed computing** and **fault-tolerant ROS 2 / DDS** capabilities:

- `distributed_compute/` — Multi-SoC heterogeneous distributed launch & parallel execution (`autoware-distributed-parallel-humble`, originally `autodrrt.computing/distribute`).
- `fmt-8.0.0/` & `src/` — Patched ROS 2 / Fast-DDS / CycloneDDS source tree for fault-tolerant communication (originally `autodrrt.core/ros2_opt`).

> Note: `COLCON_IGNORE` is placed at `ros2_opt/` so this standalone patched ROS 2 workspace is built separately rather than inline inside an Autoware `colcon` workspace.
