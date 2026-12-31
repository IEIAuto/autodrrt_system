# AutoDRRT 系统功能层（`autodrrt_system`）

[English](README.md) | [简体中文](README.zh-CN.md)

面向 **AutoDRRT 4.0** 的系统功能层仓库，支持 x86_64、NVIDIA Jetson Orin / Thor 与地平线征程 6（J6）平台，提供 ROS 2 节点与整机资源健康监控及跨平台时间同步能力。

> 说明：分布式计算与容错 ROS 2 / DDS 源码栈（`ros2_opt`，含 `src/distributed_compute`）统一维护于 [`IEIAuto/autodrrt_middleware`](https://github.com/IEIAuto/autodrrt_middleware)。

## 目录结构

```text
autodrrt_system/
├── monitor_system/               # 自研 ROS 2 诊断监控包：node_state_monitor、autodrrt_system_monitor
├── time_sync/                    # 跨平台 PTP / gPTP / PPS 时间同步配置与脚本预留目录
└── .github/
    └── CODEOWNERS                # * @IEIAuto/maintainers
```

## 快速开始

```bash
# 直接在 ROS 2 Humble 工作区编译系统监控包
source /opt/ros/humble/setup.bash
colcon build --base-paths monitor_system --symlink-install
source install/setup.bash

ros2 launch node_state_monitor node_monitor.launch.xml
ros2 launch autodrrt_system_monitor system_monitor.launch.xml network_card_id:=eth0
```

`monitor_system/`（`node_state_monitor`、`autodrrt_system_monitor`）已消除与 Autoware 的包名冲突，可直接随 `autodrrt_middleware/autoware_opt` 一起编译。

## 维护团队

由 `@IEIAuto/maintainers` 维护（见 [`.github/CODEOWNERS`](.github/CODEOWNERS)）。所有变更请通过功能分支与 Pull Request 提交。
