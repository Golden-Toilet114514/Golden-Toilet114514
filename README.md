<div align="center">

<img src="forge-banner.svg?v=python-nav" width="100%" alt="Cheng Yutianyang — 机械神教风格的个人铸造终端 / Mechanicus-inspired personal forge · C++ · Python · ROS 2 · Navigation" />

# ⚙️ 机魂静候 / The Machine Spirit Awaits

<img src="forge-transmission.svg?v=python-nav" width="680" alt="赞美万机之神 / Praise the Omnissiah · 唤醒机魂 / Awaken the machine spirit · C++ · Python · ROS 2" />

**用 C++ 与 Python 探索机器人导航，在 ROS 2 工程、仿真与调试中持续学习。**

**Exploring robot navigation with C++ and Python, learning through ROS 2 development, simulation, and debugging.**

[项目档案 / Projects](#projects) · [Python 实践 / Python](#python) · [技术工具 / Tools](#tools) · [贡献记录 / Contributions](#contributions)

</div>

## 👨‍💻 关于我 / About Me

我参与 RoboMaster VANGUARD 团队的机器人导航工程，围绕 ROS 2、Nav2 与 Gazebo 学习和实践。平时使用 C++ 与 Python，从功能包构建、消息通信，到导航决策、地图处理与定位调试，逐步理解机器人系统如何协同运行。

I contribute to robot navigation work in the RoboMaster VANGUARD team, learning and practicing with ROS 2, Nav2, and Gazebo. Using C++ and Python, I explore how robot systems fit together—from package builds and message communication to navigation decisions, map processing, and localization debugging.

## ⚙️ 关注方向 / Focus · Forge Directives

- **机器人导航 / Robot Navigation**：参与 RoboMaster 导航工程，关注 Nav2、激光定位接入与 Gazebo 仿真。<br>Contributing to RoboMaster navigation work, with a focus on Nav2, LiDAR localization integration, and Gazebo simulation.
- **Python 与 ROS 2 / Python & ROS 2**：围绕 `rclpy` 决策节点、Launch 启动编排、地图处理与诊断脚本开展实践。<br>Practicing with `rclpy` decision nodes, launch orchestration, map processing, and diagnostic scripts.
- **C++ 调试 / C++ Debugging**：从功能包依赖、消息通信到分词与递归求值，沿着具体问题定位根因。<br>Tracing concrete issues to their root causes, from package dependencies and message communication to tokenization and recursive expression evaluation.

<a id="projects"></a>

## 📜 代表项目 / Featured Projects · Forge Archives

| 项目 / Project | 具体内容 / What I Work On | 技术 / Tools |
| --- | --- | --- |
| [2027_VANGUARD_NAV](https://github.com/SCNU-Vanguard/2027_VANGUARD_NAV) | 参与的团队哨兵 / 步兵导航工程：整合定位、导航、仿真与地图工具，维护工程说明与地图移植相关记录。<br>A team navigation workspace for sentry and infantry robots, integrating localization, navigation, simulation, and map tools; my contributions include workspace documentation and map migration notes. | ROS 2 Humble · Nav2 · C++ · Python · Gazebo |
| [VANGUARD_AlgoExam · CYTY](https://github.com/Golden-Toilet114514/VANGUARD_AlgoExam/tree/CYTY) | 我的考核修复分支：处理 ROS 2 构建 / 通信配置，以及 C++ 表达式计算器的分词、括号递归与除零判断。<br>My assessment fixes cover ROS 2 build and communication configuration, plus tokenization, parenthesis recursion, and division-by-zero checks in a C++ expression evaluator. | C++ · CMake · ROS 2 |
| [rm](https://github.com/Golden-Toilet114514/rm) | 早期学习任务截图归档，记录四次任务的学习过程。<br>An early learning archive with screenshots documenting four assignments. | 学习归档 / Learning Archive |

导航工程基于团队协作与上游开源组件；以下展示工程中涉及的技术与实践方向。

The navigation workspace builds on team collaboration and upstream open-source components. The sections below highlight technologies and practices used in the project.

<a id="python"></a>

## 🐍 Python 实践 / Python · Automation Rituals

参与的导航工程中，Python 贯穿决策、启动与地图诊断。

In the navigation project I contribute to, Python supports decision logic, launch orchestration, and map diagnostics.

**[导航决策 / Decision Navigator](https://github.com/SCNU-Vanguard/2027_VANGUARD_NAV/blob/CYTY/decision_navigator.py)**

使用 `rclpy` 与 Nav2 `NavigateThroughPoses` Action 组织巡航、前哨攻击、补给和撤退防守等状态，结合裁判系统信息与里程计切换导航任务。

Uses `rclpy` and the Nav2 `NavigateThroughPoses` action to organize patrol, outpost attack, resupply, and retreat/defense states, switching navigation tasks based on referee-system data and odometry.

**[地图对齐与叠加 / Map Alignment & Overlay](https://github.com/SCNU-Vanguard/2027_VANGUARD_NAV/tree/CYTY/src/zloc_bridge/scripts)**

使用 NumPy / SciPy 对点云与 PGM 栅格地图进行平移对齐，用 Pillow 绘制叠加图，辅助检查地图与坐标偏移。

Uses NumPy and SciPy to align point clouds with PGM occupancy maps by translation, and Pillow to render overlays for inspecting map and coordinate offsets.

**[启动编排 / Launch Orchestration](https://github.com/SCNU-Vanguard/2027_VANGUARD_NAV/blob/CYTY/src/pb2025_sentry_nav/pb2025_nav_bringup/launch/localization_launch.py)**

用 Python Launch 参数与条件控制定位组件启动，处理 Z-loc 接入时的 `map → odom` 发布配置。

Uses Python launch arguments and conditions to control localization components and configure `map → odom` transform publishing when integrating Z-loc.

## 🔬 C++ 调试记录 / C++ · Diagnostic Logs

在 **[CYTY 分支的实际修改 / Changes in the CYTY Branch](https://github.com/Golden-Toilet114514/VANGUARD_AlgoExam/compare/main...CYTY)** 中：

**ROS 2 通信修复 / ROS 2 Communication Fixes**

补齐消息包依赖和配置文件安装，修正节点安装目录，统一发布端与订阅端的话题名称。

Added missing message-package dependencies and configuration-file installation, corrected the node installation directory, and matched topic names between the publisher and subscriber.

**表达式求值修复 / Expression Evaluation Fixes**

按实际数字长度终止字符串、跳过空白 token，修正去括号后的递归区间，并对除数做零值检查。

Terminated numeric strings at their actual length, skipped whitespace tokens, corrected the recursive range after removing parentheses, and checked the divisor for zero.

<a id="tools"></a>

## 🛠 技术栈 / Tech Stack · Sacred Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,python,ros,linux,cmake,git,github&amp;perline=7" alt="项目技术与工具 / Project tools: C++, Python, ROS, Linux, CMake, Git and GitHub" />
</p>

<p align="center">ROS 2 Humble · Nav2 · Gazebo · rclpy · NumPy · SciPy · Pillow</p>
<p align="center"><sub>公开项目中使用或涉及的技术与工具 · 持续学习中<br>Technologies and tools used or explored in public projects · Always learning</sub></p>

## 🦅 代码之外 / Off Duty · Beyond the Forge

战锤 40,000 爱好者。愿机魂安宁，愿每一次调试都能找到根因。

A Warhammer 40,000 enthusiast. May the machine spirit rest easy, and may every debugging session reveal its root cause.

> *赞美万机之神。 / Praise the Omnissiah.*

<a id="contributions"></a>

## 🐍 贡献记录 / Contributions · Machine Activity

每日自动生成贡献蛇动画，记录代码足迹。

A contribution snake animation, generated daily to trace my coding activity.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Golden-Toilet114514/Golden-Toilet114514/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Golden-Toilet114514/Golden-Toilet114514/output/github-snake.svg" alt="贡献蛇动画 / Contribution snake" />
</picture>

<p align="center"><sub>使用 / Made with <a href="https://github.com/mizane446/github-profile-optimizer">github-profile-optimizer</a></sub></p>
