# Week 0 — Environment Setup

**Purpose:** Prepare and verify the development environment required for Project 1: Mobile Robot with Vision Tracking.

Week 0 is an environment-preparation stage, not a separate implementation repository. Record what was installed and how the environment was checked so the setup can be reproduced.

## Environment checklist

Fill in only tools actually installed and verified.

| Area | Tool / component | Version / notes | Verified |
|---|---|---|---|
| Operating system | Ubuntu / WSL2 | Add exact distribution and version | [ ] |
| Programming | Python | Add `python3 --version` output | [ ] |
| Programming | C/C++ compiler | Add compiler and version | [ ] |
| Robotics middleware | ROS 2 | Add distribution and version | [ ] |
| Simulation | Gazebo | Add version | [ ] |
| Visualization | RViz | Add version | [ ] |
| Development | VS Code | Add version / relevant extensions | [ ] |
| Version control | Git | Add `git --version` output | [ ] |
| Build tools | colcon | Add version | [ ] |

## Verification commands

Run the commands that apply to the installed environment:

```bash
uname -a
python3 --version
git --version
ros2 --version
gz sim --version
rviz2 --help
colcon version-check
```

If a command is unavailable in the current shell, mark it *not verified* rather than assuming it works.

## Record

- Operating system and distribution
- Installed tool versions
- Installation and configuration issues
- Verification commands and successful outputs
- Relevant environment configuration (never secrets)
- Official installation guides used

## Do not upload

Virtual environments, installers, OS images, package caches, private keys, access tokens, passwords, personal machine paths, or secret-bearing `.env` files.

## Completion criteria

- [ ] Required tools installed
- [ ] Version commands checked
- [ ] ROS 2 environment sourced successfully (if installed)
- [ ] Gazebo and RViz launch checks completed (if installed)
- [ ] Git identity and GitHub remote workflow tested
- [ ] Issues and fixes documented

**Status:** Template. Add actual versions and verification results as confirmed.
