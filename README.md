<div align="center">

<img src="forge-banner.svg?v=python-nav" width="100%" alt="Cheng Yutianyang — 机械神教风格的个人铸造终端，C++ · Python · ROS 2 · Navigation" />

# The Machine Spirit Awaits ⚙️

<img src="forge-transmission.svg?v=python-nav" width="680" alt="Praise the Omnissiah · Awaken the machine spirit · C++ · Python · ROS 2" />

**用 C++ 与 Python 探索机器人导航，在 ROS 2 工程、仿真与调试中持续学习。**

[Forge Archives](#projects) · [Python Rituals](#python) · [Sacred Tools](#tools) · [Machine Activity](#contributions)

</div>

## ⚙️ Focus / Forge Directives

- **Robot Navigation**：参与 RoboMaster 导航工程，关注 Nav2、激光定位接入与 Gazebo 仿真。
- **Python & ROS 2**：围绕 `rclpy` 决策节点、Launch 启动编排、地图处理与诊断脚本开展实践。
- **C++ Debugging**：从功能包依赖、消息通信到分词与递归求值，沿着具体问题定位根因。

<a id="projects"></a>

## 📜 Featured Projects / Forge Archives

| Project | What I Work On | Tools |
| --- | --- | --- |
| [2027_VANGUARD_NAV](https://github.com/SCNU-Vanguard/2027_VANGUARD_NAV) | 参与的团队哨兵 / 步兵导航工程：整合定位、导航、仿真与地图工具，维护工程说明与地图移植相关记录 | ROS 2 Humble · Nav2 · C++ · Python · Gazebo |
| [VANGUARD_AlgoExam · CYTY](https://github.com/Golden-Toilet114514/VANGUARD_AlgoExam/tree/CYTY) | 我的考核修复分支：处理 ROS 2 构建 / 通信配置，以及 C++ 表达式计算器的分词、括号递归与除零判断 | C++ · CMake · ROS 2 |
| [rm](https://github.com/Golden-Toilet114514/rm) | 早期学习任务截图归档，记录四次任务的学习过程 | Learning Archive |

<sub>导航工程基于团队协作与上游开源组件；以下展示工程中涉及的技术与实践方向。</sub>

<a id="python"></a>

## 🐍 Python / Automation Rituals

参与的导航工程中，Python 贯穿决策、启动与地图诊断：

- **[Decision Navigator](https://github.com/SCNU-Vanguard/2027_VANGUARD_NAV/blob/CYTY/decision_navigator.py)** — 使用 `rclpy` 与 Nav2 `NavigateThroughPoses` Action 组织巡航、前哨攻击、补给和撤退防守等状态，结合裁判系统信息与里程计切换导航任务。
- **[Map Alignment & Overlay](https://github.com/SCNU-Vanguard/2027_VANGUARD_NAV/tree/CYTY/src/zloc_bridge/scripts)** — 使用 NumPy / SciPy 对点云与 PGM 栅格地图进行平移对齐，用 Pillow 绘制叠加图，辅助检查地图与坐标偏移。
- **[Launch Orchestration](https://github.com/SCNU-Vanguard/2027_VANGUARD_NAV/blob/CYTY/src/pb2025_sentry_nav/pb2025_nav_bringup/launch/localization_launch.py)** — 用 Python Launch 参数与条件控制定位组件启动，处理 Z-loc 接入时的 `map → odom` 发布配置。

## 🔬 C++ / Diagnostic Logs

在 **[CYTY 分支的实际修改](https://github.com/Golden-Toilet114514/VANGUARD_AlgoExam/compare/main...CYTY)** 中：

- **ROS 2 通信修复**：补齐消息包依赖和配置文件安装，修正节点安装目录，统一发布端与订阅端的话题名称。
- **表达式求值修复**：按实际数字长度终止字符串、跳过空白 token，修正去括号后的递归区间，并对除数做零值检查。

<a id="tools"></a>

## 🛠 Tech Stack / Sacred Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,python,ros,linux,cmake,git,github&amp;perline=7" alt="Project tools: C++, Python, ROS, Linux, CMake, Git and GitHub" />
</p>

<p align="center">ROS 2 Humble · Nav2 · Gazebo · rclpy · NumPy · SciPy · Pillow</p>
<p align="center"><sub>公开项目中使用或涉及的技术与工具 · 持续学习中</sub></p>

## 🦅 Off Duty / Beyond the Forge

战锤 40,000 爱好者。愿机魂安宁，愿每一次调试都能找到根因。

> *Praise the Omnissiah.*

<a id="contributions"></a>

## 🐍 Contributions / Machine Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Golden-Toilet114514/Golden-Toilet114514/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Golden-Toilet114514/Golden-Toilet114514/output/github-snake.svg" alt="Contribution snake" />
</picture>

<p align="center"><sub>Made with <a href="https://github.com/mizane446/github-profile-optimizer">github-profile-optimizer</a></sub></p>
