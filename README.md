[![Tianxiang Liao · Robotics Engineering · 合成轨迹与位置误差](assets/header.svg)](https://ev-instinct.github.io/instinct-robotics-console/robot/)

**廖天祥**　北京科技大学天津学院 · 计算机科学与技术本科在读　｜　求职方向　机器人系统集成与应用开发

## [RK3588 双系统移动机器人](https://ev-instinct.github.io/instinct-robotics-console/robot/)

我基于厂商的麦轮底盘和 RT-Thread 固件，完成 Linux 侧通信适配、激光建图调试和 Windows 控制台开发。

| 工程方向 | 我做的改动 | 验证结果 |
|---|---|---|
| [SLAM 建图](https://ev-instinct.github.io/instinct-robotics-console/robot/#R13) | 修正 Karto 搜索网格与扫描时间基准 | 从首帧退出恢复到静态出图，**288 × 248 格**，约 **0.7 Hz** |
| [地图续建](https://ev-instinct.github.io/instinct-robotics-console/robot/#R50) | 分别校验保存文件和位姿图约束 | 拦截无约束样图，成功加载含 **40 条约束**的旧图 |
| [雷达可视化](https://ev-instinct.github.io/instinct-robotics-console/robot/#R61) | 分层绘制点云，静止时匹配相邻帧 | 两段静止录屏共 **1,343 帧**，**0 帧**触发画面异常阈值 |

**[交互展示](https://ev-instinct.github.io/instinct-robotics-console/robot/)**　·　[系统架构](https://ev-instinct.github.io/instinct-robotics-console/robot/#architecture)　·　[实验数据](https://ev-instinct.github.io/instinct-robotics-console/robot/#lab)　·　[小车源码](https://github.com/EV-Instinct/rk3588-ros2-mobile-robot)

### 其他工程

**[Instinct Robotics · 机器人控制台](https://github.com/EV-Instinct/instinct-robotics-console)**　Python / Qt / React<br>
我将原始轮速反馈与融合位姿分别显示，并用五种模拟状态验证界面如何响应数据中断。[在线体验](https://ev-instinct.github.io/instinct-robotics-console/)

**[RoadVision · 道路车辆跟踪与计数](https://github.com/EV-Instinct/roadvision-yolo-tracking)**　YOLOv8 / ByteTrack / OpenCV<br>
按轨迹 ID 去重，逐帧写入并读回 242 帧视频。1080p 测试中，单帧推理中位耗时 **29.7 ms**。[轨迹示例](https://github.com/EV-Instinct/roadvision-yolo-tracking/blob/main/assets/trace.svg)

---

华北五省大学生机器人大赛虚拟数字场景挑战赛国家一等奖（队长） · 国家奖学金
