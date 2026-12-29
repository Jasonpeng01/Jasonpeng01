# Jasonpeng01

我用 C++ 和 Python 做机器人仿真、计算机视觉和传感器实验，也喜欢把算法做成可以亲手试一试的交互作品。

## [一笔江山](https://jasonpeng01.github.io/ink-mountains/)

拖出一条山脊，点水看涟漪，轻触天空惊起飞雁。选一个喜欢的天色，题字后把画存下来。

[![一笔江山 · 点击进入互动山水画](ink-mountains.jpg)](https://jasonpeng01.github.io/ink-mountains/)

[在线作画](https://jasonpeng01.github.io/ink-mountains/) · [查看 Canvas 与 Web Audio 源码](https://github.com/Jasonpeng01/ink-mountains)

## 机器人与感知

### [在线体验点云实验室](https://jasonpeng01.github.io/robotics-labs/)

同一座货场，只有一次扫描看到了右侧的墙。拖动时间轴，比较标准 ICP 和截尾 ICP 如何对齐货车与龙门吊。还可以改变体素大小和聚类半径，观察哪些细节会消失，哪些货箱会被合并。

[![点云实验室 · 配准轨迹与误差曲线](https://raw.githubusercontent.com/Jasonpeng01/robotics-labs/main/preview.jpg)](https://jasonpeng01.github.io/robotics-labs/)

[算法源码与本地 PCD 报告](https://github.com/Jasonpeng01/robotics-labs) · [自动测试](https://github.com/Jasonpeng01/robotics-labs/actions/workflows/test.yml)

| 项目 | 可以从这里开始 |
| --- | --- |
| [TurtleBot3 导航控制台](https://github.com/Jasonpeng01/ROS2-) | 在 Gazebo 里打开一个世界，用 Qt 面板切换建图和导航，跟踪地图、里程计与路径。 |
| [ROS 2 机器人实验](https://github.com/Jasonpeng01/robotics-labs) | 在 RViz 回放点云，在 Gazebo 查看矿山场景、差速巡检车和 Lite3 仿真脚本。 |
| [myCobot 280 指令控制台](https://github.com/Jasonpeng01/mycobot-command-studio) | 输入“招手”，从关键词解析跟到动作队列。默认演示模式无需连接机械臂。 |
| [智瞳护林](https://github.com/Jasonpeng01/forest-vision-lab) | 查看 YOLO 检测、热力图和林业诊断报告如何衔接，比较离线规则与模型输出。 |

## 创作与学习

- [AI 创作课堂](https://github.com/Jasonpeng01/ai-camp-platform) · 在网页或微信小程序里选择画风、意象和节奏，查看提示词如何变化，再把作品合成短片。
- [机器学习实验](https://github.com/Jasonpeng01/machine-learning-labs) · 从 Cora 论文引用图上的注意力网络，到手势识别、聚类、图像分类和时间序列异常检测。

## 从传感器到电路

- [STM32 传感器实验](https://github.com/Jasonpeng01/stm32-sensor-labs) · 用两路软件 I²C 读取六轴传感器并驱动 OLED，或用光敏信号调节 LED 亮度。
- [RV32I 点阵控制器](https://github.com/Jasonpeng01/rv32i-dot-matrix) · 用 Python 生成 Logisim 电路，观察一段汇编如何初始化 32×32 点阵，再用仿真测试验证移动与回绕。
