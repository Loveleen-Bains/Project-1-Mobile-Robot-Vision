# Project 1 — Mobile Robot with Vision Tracking

> An eight-week, project-based robotics journey: build a mobile robot that can perceive its environment, detect and track visual targets, localize itself, navigate autonomously, and respond to obstacles.

**Author:** Loveleen Bains  
**Focus:** Robotics · ROS 2 · Python · C++ · Computer Vision · Autonomous Navigation  
**Status:** In progress

## Project goal

Build a mobile robot that can perceive its environment, detect and track visual targets, navigate autonomously, and respond to obstacles in real time. Simulation is the recommended development environment; physical hardware is optional.

## Roadmap

| Week | Focus | Repository / evidence | Status |
|---|---|---|---|
| 0 | Environment setup | [Setup notes](docs/week-00-environment-setup.md) | Documented |
| 1 | Robot Telemetry & Diagnostics CLI | [robot-telemetry-diagnostics](https://github.com/Loveleen-Bains/robot-telemetry-diagnostics) | Completed |
| 2 | Robotics fundamentals & differential-drive simulator | [Project 1 — Week 2 Robotics Fundamentals](https://github.com/Loveleen-Bains/Project-1-Week-2-Robotics-Fundamentals) | In progress |
| 3 | ROS 2 core | Planned | Not started |
| 4 | Sensors & computer vision | Planned | Not started |
| 5 | Localization & mapping | Planned | Not started |
| 6 | Autonomous navigation | Planned | Not started |
| 7 | Target tracking & behavior | Planned | Not started |
| 8 | Integration & final demo | Planned | Not started |

> Week 0 is environment preparation, not a separate coding project. Week 1 is the first implementation project: RoboDiag. The week numbers follow the learning roadmap, not repository numbering.

## Workflow

1. Learn the concepts required for the week's objective.
2. Implement a small, testable engineering component.
3. Run it and capture evidence.
4. Document design decisions, experiments, issues, and results.
5. Push the implementation to its dedicated repository.
6. Update this hub with its link and verified status.

## Repository organization

This hub is the roadmap and documentation home. Each substantial week's implementation lives in its own repository; repositories are linked, not nested Git repositories.

A typical weekly repository may contain:

```text
week-XX-project-name/
├── README.md
├── src/
├── docs/
├── tests/
├── data/       # small, safe sample data when relevant
├── assets/     # diagrams, screenshots, demo media
├── requirements.txt  # when applicable
└── .gitignore
```

Use only folders that make sense for that week's implementation. ROS 2 packages, C++ projects, and simulation work may use their conventional layouts.

## Documentation

- [Week 0 — Environment setup](docs/week-00-environment-setup.md)
- [Project architecture](docs/project-architecture.md)
- [Weekly progress log](docs/weekly-progress.md)

## Tools and technologies

The roadmap may use Python, C++, Linux/Ubuntu, Git/GitHub, ROS 2, Gazebo, RViz, OpenCV, YOLO, SLAM, AMCL, Nav2, and sensor interfaces. Tools will be introduced as required. This list is not a claim that every component is already implemented.

## Engineering standards

- Keep code modular and readable.
- Include reproducible run instructions.
- Add tests where practical and report actual results.
- Explain thresholds, assumptions, and limitations.
- Never commit credentials, access tokens, secret-bearing `.env` files, virtual environments, build outputs, or personal machine paths.
- Use small, representative sample data and check licenses before adding external assets.

## Current implementation

The first implementation repository is [RoboDiag — Robot Telemetry & Diagnostics CLI](https://github.com/Loveleen-Bains/robot-telemetry-diagnostics). It ingests simulated robot telemetry, validates readings, performs rule-based diagnostics, classifies robot health, and generates reports. Its README records the implemented features and test results.

Week 2 has a dedicated [Robotics Fundamentals & Differential-Drive Simulator repository](https://github.com/Loveleen-Bains/Project-1-Week-2-Robotics-Fundamentals). Its initial repository foundation, roadmap images, vector implementations, and matrix implementations have been published. The Angles & Rotations component has now been implemented and tested locally, including angle conversion, trigonometry, `atan2` heading calculation, angle normalization, 2D rotation matrices, vector and point rotation, and a labelled Matplotlib GUI visualization. The Week 2 [README](https://github.com/Loveleen-Bains/Project-1-Week-2-Robotics-Fundamentals/blob/main/README.md) and [Angles & Rotations implementation report](https://github.com/Loveleen-Bains/Project-1-Week-2-Robotics-Fundamentals/blob/main/docs/reports/angles-and-rotations.md) document this milestone. The Angles & Rotations source files are still awaiting Git synchronization; coordinate frames and the remaining Week 2 topics are not yet complete.

This hub will be updated as each weekly repository is created and verified.

---

*Learn · Build · Test · Document · Improve*