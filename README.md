![Instinct · Robotics and Systems Integration](assets/header.svg)

# 廖天祥 · Robotics Developer

北京科技大学天津学院 · 计算机科学与技术本科在读　｜　求职方向 **机器人系统集成 / 应用开发实习**

### [主项目 · RK3588 移动机器人｜打开交互式工程记录 ↗](https://ev-instinct.github.io/instinct-robotics-console/robot/)

我在厂商双系统底盘上接入 ROS 2，修复 SLAM 首帧退出和扫描时间错位，恢复 **288 × 248 格静态地图**。我也开发了 Windows 控制台，用两路指令和独立的里程计采样定位反馈缺口。

[查看 64 条工程记录](https://ev-instinct.github.io/instinct-robotics-console/robot/#cases)　·　[拖动查看点动指令与雷达画面统计](https://ev-instinct.github.io/instinct-robotics-console/robot/#lab)　·　[比较四组文件快照](https://ev-instinct.github.io/instinct-robotics-console/robot/#diff)

[小车实测与复现](https://github.com/EV-Instinct/rk3588-ros2-mobile-robot) · [打开交互诊断台](https://ev-instinct.github.io/instinct-robotics-console/) · [查看轨迹统计](https://github.com/EV-Instinct/roadvision-yolo-tracking)

## 项目与现场记录

| 项目 | 我解决的问题 | 直接查看 |
|---|---|---|
| **[01　RK3588 双系统移动机器人](https://github.com/EV-Instinct/rk3588-ros2-mobile-robot)** <br> C++ · ROS 2 Foxy · micro-ROS | 建图节点在第一帧退出。修正搜索网格，再核对扫描时间与 TF，恢复静态地图输出。 | [排障过程](https://github.com/EV-Instinct/rk3588-ros2-mobile-robot/blob/main/docs/slam.md) · [配对实验](https://github.com/EV-Instinct/rk3588-ros2-mobile-robot/blob/main/docs/bench.md) |
| **[02　Instinct Robotics 控制台](https://github.com/EV-Instinct/instinct-robotics-console)** <br> PySide6 · React · TypeScript | 12 秒内融合里程计有 360 帧，原始里程计却是 0 帧。通过独立订阅与台架观察，区分位姿估计和车轮反馈。 | [状态诊断](https://github.com/EV-Instinct/instinct-robotics-console/blob/main/src/studioLogic.ts) · [在线演示](https://ev-instinct.github.io/instinct-robotics-console/) |
| **[03　RoadVision 道路视觉](https://github.com/EV-Instinct/roadvision-yolo-tracking)** <br> Python · YOLOv8 · ByteTrack | 用轨迹历史减少检测线附近的重复计数，并逐帧核对录像和导出结果。 | [轨迹图](https://github.com/EV-Instinct/roadvision-yolo-tracking/blob/main/assets/trace.svg) · [核心测试](https://github.com/EV-Instinct/roadvision-yolo-tracking/blob/main/tests/test_core_pipeline.py) |

[![RK3588 静态建图工作台](https://raw.githubusercontent.com/EV-Instinct/rk3588-ros2-mobile-robot/main/assets/mapping.png)](https://github.com/EV-Instinct/rk3588-ros2-mobile-robot)

*实车静态建图 · 点击查看 C++ 节点、地图保存记录与 Foxy 容器测试。*

## 离线复现

- **ROS 2 Foxy**　[用容器编译并测试两个节点](https://github.com/EV-Instinct/rk3588-ros2-mobile-robot#复现实验)。通过合成扫描与位姿测试消息时序、传感器配对和数据过期。
- **Windows 控制台**　[下载诊断演示](https://github.com/EV-Instinct/instinct-robotics-console/releases/tag/v0.2.0)。离线查看五种设备状态，比较雷达中断与融合数据过期。
- **计算机视觉**　[九帧越线实验](https://github.com/EV-Instinct/roadvision-yolo-tracking/blob/main/demo_count.py)。Python 标准库即可运行，无需模型或 GPU。

## 开发与实践

- **机器人集成**　Linux、ROS 2、TF2、SLAM Toolbox、激光雷达与 IMU 联调。
- **应用开发**　C++、Python、TypeScript、Qt WebEngine、WebSocket、OpenCV。
- **竞赛与荣誉**　华北五省大学生机器人大赛虚拟数字场景挑战赛国家一等奖（队长）、国家奖学金。
