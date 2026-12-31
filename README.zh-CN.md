# AutoDRRT 系统功能层（`autodrrt_system`）

[English](README.md) | [简体中文](README.zh-CN.md)

面向 **AutoDRRT 4.0** 的系统功能层仓库，支持 x86_64、NVIDIA Jetson Orin / Thor 与地平线征程 6（J6）平台，提供多 SoC 分布式计算、容错 ROS 2 / DDS 通信（`ros2_opt`）、系统健康监控及时间同步能力。

## 目录结构

```text
autodrrt_system/
├── ros2_opt/                     # 合并后的分布式计算 + 容错 ROS 2 / DDS 源码栈
│   ├── distributed_compute/      # 多 SoC 异构分布式启动与并行执行框架（autoware-distributed-parallel-humble）
│   ├── fmt-8.0.0/                # 内置 fmt 依赖源码
│   └── src/                      # 容错优化版 ROS 2 / Fast-DDS / CycloneDDS 源码树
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

- 多 SoC 分布式计算与容错 ROS 2 编译说明见 [`ros2_opt/README.md`](ros2_opt/README.md)。

## Colcon 工作区隔离说明

- `ros2_opt/` 目录放置了 `COLCON_IGNORE`，通过主仓 `AutoDRRT/repos/common.repos` 拉入工作区时不会干扰 Autoware 主工程的 `colcon build`，需要部署容错栈时请单独编译。
- `monitor_system/`（`node_state_monitor`、`autodrrt_system_monitor`）已消除与 Autoware 的包名冲突，可直接随主工作区一起编译。

## 维护团队

由 `@IEIAuto/maintainers` 维护（见 [`.github/CODEOWNERS`](.github/CODEOWNERS)）。所有变更请通过功能分支与 Pull Request 提交。
