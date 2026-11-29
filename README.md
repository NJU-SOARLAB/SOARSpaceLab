<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/soarspacelab-lockup-dark.svg">
  <img src="assets/soarspacelab-lockup-light.svg" alt="SOARSpaceLab" width="420">
</picture>

<h3>Space-Robot Simulation and Teleoperation Platform</h3>

<p><strong>空间机器人仿真与遥操作平台 · orbital physics, dual-arm manipulation and VR control for free-flying space robots</strong></p>

<p>
  <a href="https://www.soar-lab.org/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/institutions-dark.png">
      <img src="assets/institutions.png" alt="Nanjing University · SOARLAB" width="560">
    </picture>
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Open_Source_Late_2026-E8562A?style=flat-square" alt="Open Source Late 2026">
  <img src="https://img.shields.io/badge/Isaac_Sim-6.2.0-76B900?style=flat-square" alt="Isaac Sim 6.2.0">
  <img src="https://img.shields.io/badge/Core-C%2B%2B20_%7C_PhysX-00599C?style=flat-square" alt="C++20 PhysX">
  <img src="https://img.shields.io/badge/Platform-Linux_x86__64_%7C_NVIDIA_RTX-1F8EA3?style=flat-square" alt="Linux RTX">
  <a href="https://www.soar-lab.org/"><img src="https://img.shields.io/badge/Lab-SOARLAB@NJU-0F2F48?style=flat-square" alt="SOARLAB"></a>
</p>

<p>
  <a href="#english">English</a> &nbsp;·&nbsp;
  <a href="#中文">中文简介</a> &nbsp;·&nbsp;
  <a href="#soarlab-space-open-source-stack">SOARLAB Space Open-Source Stack</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

</div>

<p align="center">
  <img src="assets/soarspacelab-overview.jpg" alt="SOARSpaceLab Dashboard with SR-500 dual-arm free-flying space robot" width="920">
</p>

> **Coming Soon (Late 2026):** This repository is the official public release home for **SOARSpaceLab**. Public asset packaging, licensing finalization, and open-source documentation are currently in progress for release at the end of 2026. Star or watch this repository to follow release updates.

---

<a id="english"></a>

## Overview

**SOARSpaceLab** is a space-robot simulation and teleoperation platform built by **SOARLAB (Flying General Intelligence Lab), School of Intelligence Science and Technology, Nanjing University**.

A native C++20 simulation core running on NVIDIA Isaac Sim / PhysX brings solar-system ephemerides, free-flying dual-arm space robots, operable spacecraft, isolated algorithm processes, a browser Dashboard, and PICO VR teleoperation under one persistent run manager.

### Key Capabilities

- **Unified Solar-System & Contact Physics:** 34 natural bodies follow SPICE ephemerides while robots, stations, and spacecraft evolve under gravity, propulsion, actuation, and contact. Double-precision global orbital coordinates are decoupled from local PhysX contact solving, with automatic level-of-detail (LoD) switching between full-physics near-field and rigid-body far-field dynamics.
- **Native C++ Simulation Core:** World clock, orbital gravity and contact, thrusters and reaction wheels, propellant and mass bookkeeping, and the electro-thermal network all execute in C++ (configurable at 30 / 50 / 100 Hz) without Python in the per-step physics path.
- **Free-Flying Dual-Arm Robots & Operable Spacecraft:** Supports the SR-500 dual-arm space-robot family (automatic arm stow/deploy, physical tool exchange, work lights, thermal management) alongside modular operable spacecraft such as the ISS and orbital servicing targets.
- **Isolated Algorithm Processes (RobotIO) & Agent Interface:** Control, planning, perception, flight-controller (including PX4 SITL), and onboard agent processes connect over unified observations, actuator leases, and atomic command batches in Python or C++.
- **RTX Rendering, Dashboard & VR Teleoperation:** On-demand onboard cameras with NVENC HEVC streaming, persistent sessions with world archives, scenario presets, event logging, and unified browser + PICO headset teleoperation.

---

<a id="中文"></a>

## 中文简介

**SOARSpaceLab** 是南京大学智能科学与技术学院 **SOARLAB（飞行通用智能课题组）** 研发的**空间机器人仿真与遥操作平台**。平台以运行在 NVIDIA Isaac Sim / PhysX 上的原生 C++20 仿真核心为底座，将太阳系星历轨道动力学、自由漂浮双臂空间机器人、可操作航天器、独立算法进程、浏览器控制台与 PICO VR 遥操作整合在统一的会话与运行管理框架之下。

### 核心能力

- **统一轨道动力学与接触物理**：34 颗自然天体遵循 SPICE 真实星历，机器人与航天器在引力、推力、执行器与接触力下连续演化；全局双精度轨道坐标与局部 PhysX 接触求解解耦，并支持近场完整物理与远场刚体动力学之间的自动物理细节层级（LoD）切换。
- **原生 C++ 仿真核心**：世界时钟、引力与接触、主推/姿控与动量轮、推进剂质量更新及电热网络全部在 C++ 端推进（支持 30 / 50 / 100 Hz 可配置），单步物理主路径不依赖 Python。
- **自由漂浮双臂机器人与可操作航天器**：内置 SR-500 系列双臂空间机器人（机械臂自动收展、末端工具物理换装、作业灯光与热管理）及模块化可操作航天器模板（含国际空间站及多轨道在轨服务场景）。
- **独立算法接口（RobotIO）与智能体接入**：感知、规划、控制、飞控（支持 PX4 软件在环）及星载智能体均作为独立 Python / C++ 进程接入，通过统一观测、执行器控制租约与原子指令批次闭环运行。
- **RTX 渲染、Web 控制台与 VR 遥操作**：按需星载相机渲染与 NVENC HEVC 图传，配合持久化会话、世界存档、预设场景库、事件日志及浏览器 / PICO 头显双端遥操作。

> **开源计划**：公开资产包整理、许可确认与开源文档准备正在进行中，**预计于 2026 年底在本仓库正式开源**。欢迎 Star / Watch 关注发布动态。

### 全栈闭环架构（SOARLAB Space Open-Source Stack）

<p align="center">
  <img src="assets/space-stack-architecture-zh.png" alt="AI Agent 驱动的空间机器人全栈闭环架构图" width="920">
</p>

---

<a id="soarlab-space-open-source-stack"></a>

## SOARLAB Space Open-Source Stack (Late 2026)

<p align="center">
  <img src="assets/space-stack-architecture-en.png" alt="AI-Agent-Driven Space-Robot Stack Architecture (English)" width="920">
</p>

> Full stack overview page / 开源全景页: [**www.soar-lab.org/space-stack/**](https://www.soar-lab.org/space-stack/) · [**中文版**](https://www.soar-lab.org/zh/space-stack/)

| Pillar | Repository | Focus |
| --- | --- | --- |
| **Perception / 感知** | [**NJU-SOARLAB/D2SLAM2.0**](https://github.com/NJU-SOARLAB/D2SLAM2.0) | Aerial swarm collaborative SLAM & planetary/lunar powered-descent VIO on ROS 2 |
| **Simulation / 仿真** | [**NJU-SOARLAB/SOARSpaceLab**](https://github.com/NJU-SOARLAB/SOARSpaceLab) | Space-robot orbital physics, dual-arm manipulation & VR teleoperation platform *(this repo)* |
| **Mechanical Design / 机械设计构建** | [**NJU-SOARLAB/SOARWorkBench**](https://github.com/NJU-SOARLAB/SOARWorkBench) | Agent-oriented parametric CAD & mechanical design workbench for complex robots |

---

<a id="citation"></a>

## Citation

```bibtex
@software{soarspacelab,
  author       = {Xu, Hao and {SOARSpaceLab contributors}},
  title        = {{SOARSpaceLab}: Space-Robot Simulation and Teleoperation Platform},
  organization = {SOARLAB, School of Intelligence Science and Technology, Nanjing University},
  year         = {2026},
  url          = {https://github.com/NJU-SOARLAB/SOARSpaceLab}
}
```

## Contact

- Lab Website: [https://www.soar-lab.org/](https://www.soar-lab.org/)
- Organization: SOARLAB, School of Intelligence Science and Technology, Nanjing University
