# Week 0 — Robotics Development Environment Setup

**Status:** Complete  
**Purpose:** Prepare and verify the development environment required for Project 1: Mobile Robot With Vision Tracking.

Week 0 established the software foundation for subsequent robotics development, simulation, visualization and project work.

## 1. System environment

| Component | Configured environment |
|---|---|
| Host OS | Windows |
| Linux environment | WSL2 |
| WSL version | 2.7.14.0 |
| Kernel | 6.18.33.2-2 |
| Ubuntu | 26.04 LTS — Resolute |
| Architecture | x86_64 / amd64 |
| GPU | NVIDIA GeForce RTX 4050 Laptop GPU |
| NVIDIA driver | 581.86 |
| CUDA | 13.0 |

## 2. Core robotics toolchain

| Tool | Version / setup | Validation recorded in the report |
|---|---|---|
| ROS 2 | Lyrical | `ros2 doctor --report` |
| Gazebo Sim | 10.5.0 | `gz sim --version` |
| RViz2 | Installed with ROS 2 desktop | RViz2 launches successfully |
| colcon | 0.20.0 | `colcon version-check` |
| Git / GitHub | Installed | Repository workflow ready |
| Python | Installed | Development environment ready |
| C/C++ | Installed | Development environment ready |
| VS Code | Installed | Editor ready |

## 3. Week 0 outcome

A robotics development environment was established using Windows and WSL2 with Ubuntu 26.04 LTS. The report records the available ROS 2, Gazebo, RViz2 and colcon toolchain, along with Python, C/C++, Git/GitHub and VS Code.

The environment is prepared to support the learning and implementation work in the following project weeks. This records the setup state described in the Week 0 report; it does not imply that every later robotics feature or GPU-accelerated workflow has been implemented.

## 4. Supporting report

The original two-page Week 0 report contains the formatted system-environment and toolchain tables and the Week 0 completion summary. Keep that report in `docs/reports/` as a downloadable DOCX (and optionally PDF). The README uses this concise summary so visitors can understand the setup without opening a document or scrolling through full-page screenshots.

## 5. Reproduction and verification commands

Use these commands when rechecking the environment:

```bash
uname -a
python3 --version
git --version
ros2 doctor --report
gz sim --version
rviz2
colcon version-check
```

Not every command is expected to produce the same output on other machines. Versions above describe the configuration recorded in this project's Week 0 report.

## 6. Completion checklist

- [x] Windows + WSL2 development environment prepared
- [x] Ubuntu distribution and system configuration recorded
- [x] ROS 2 and Gazebo versions recorded
- [x] RViz2 launch validation recorded
- [x] colcon, Git/GitHub, Python and C/C++ available
- [x] VS Code installed and ready

**Week 0 — Complete.**
