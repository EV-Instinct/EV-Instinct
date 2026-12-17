# 廖天祥 · 机器人系统集成与应用开发

我在 RK3588 双系统小车上做 ROS 2 联调，也为它开发了 Windows 控制台。

**[查看小车实测与功能改进 ↗](https://ev-instinct.github.io/instinct-robotics-console/robot/)**　·　[在线体验诊断台](https://ev-instinct.github.io/instinct-robotics-console/)　·　[小车源码](https://github.com/EV-Instinct/rk3588-ros2-mobile-robot)

| 遇到的问题 | 我的判断与改法 | 验证结果 |
|---|---|---|
| [雷达有数据，地图却是空的](https://ev-instinct.github.io/instinct-robotics-console/robot/#R13) | 扫描比坐标变换快了 2～20 ms。我修正搜索网格，再把扫描时间前移半个周期。 | 实车恢复出图，静态地图 **288 × 248 格** |
| [地图保存了，却无法续建](https://ev-instinct.github.io/instinct-robotics-console/robot/#R50) | 文件齐全仍可能缺少位姿约束。我把保存和加载拆成两次检查。 | **4 份文件**逐一校验，无约束样图被拦截，含 **40 条约束**的旧图加载成功 |
| [车没动，墙面却在闪](https://ev-instinct.github.io/instinct-robotics-console/robot/#R61) | 整屏重绘会放大采样抖动。我改用 SVG 分层绘制，静止时匹配邻近点。 | 两段静止录屏共 **1,343 帧**，**0 帧**触发画面异常阈值 |
| [界面有位姿，底盘有反馈吗？](https://ev-instinct.github.io/instinct-robotics-console/robot/#R45) | 我把融合估计和轮速反馈分开显示，同时核对 5 路话题。 | **12 秒**内融合里程计 **360 帧**，原始里程计 **0 帧** |

[查看 8 个模块的 64 条改进记录](https://ev-instinct.github.io/instinct-robotics-console/robot/#cases)　·　[打开实测曲线](https://ev-instinct.github.io/instinct-robotics-console/robot/#lab)

[双系统启动](https://ev-instinct.github.io/instinct-robotics-console/robot/#R02) · [遥控松键](https://ev-instinct.github.io/instinct-robotics-console/robot/#R31) · [导航判停](https://ev-instinct.github.io/instinct-robotics-console/robot/#R25) · [语音交互](https://ev-instinct.github.io/instinct-robotics-console/robot/#R30) · [断线恢复](https://ev-instinct.github.io/instinct-robotics-console/robot/#R55)

### 我的项目

- **[RK3588 移动机器人](https://github.com/EV-Instinct/rk3588-ros2-mobile-robot)**　C++ · ROS 2 · SLAM Toolbox · Nav2
- **[Instinct Robotics 控制台](https://github.com/EV-Instinct/instinct-robotics-console)**　Python · Qt · React · TypeScript
- **[RoadVision 道路视觉](https://github.com/EV-Instinct/roadvision-yolo-tracking)**　用轨迹历史减少越线重复计数，逐帧写入并读回 **242 帧**视频。

北京科技大学天津学院 · 计算机科学与技术本科在读　｜　机器人系统集成 / 应用开发实习

华北五省大学生机器人大赛虚拟数字场景挑战赛国家一等奖（队长） · 国家奖学金
