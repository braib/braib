# Hi, I'm Bhavish Rai B

**Robotics Research Engineer at IRDPL, Pune**

I build teams of robots that plan together using language models, and get them running on real hardware with ROS 2.

[![Portfolio](https://img.shields.io/badge/Portfolio-braib.github.io-2ea44f)](https://braib.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bhavish_Rai_B-0A66C2)](https://www.linkedin.com/in/bhavish-rai-b-761421231/)
[![arXiv](https://img.shields.io/badge/arXiv-2511.22354-B31B1B)](https://arxiv.org/abs/2511.22354)

## About me

- Before IRDPL: multi-robot task and path planning at IIT Gandhinagar, with [CoMuRoS](https://comuros.github.io)
- Building a hexapod with my own walking code
- B.E. in Robotics and Automation, Sahyadri College of Engineering and Management, Mangaluru (2021-2025)

## Featured projects

| Project | What it does | Links |
|:--|:--|:--|
| **CoMuRoS** | An LLM splits one plain-language goal between different robots and replans when something goes wrong. 9/10 object recoveries on real robots. | [Website](https://comuros.github.io), [Video](https://youtu.be/9zOm0uG16YQ), [Paper](https://arxiv.org/abs/2511.22354) |
| **TutorBot** | A robot tutor with two SO-101 arms. It gives students directions, not answers, while they build something. | [Video](https://youtu.be/prKxY8W90FI) |
| **Language-guided pick and place** | Type a command and a simulated Franka arm carries it out, using Gemini, GroundingDINO and MuJoCo. | [Code](https://github.com/braib/vla_task) |
| **Poultry Patrol Robot** | Finds sick chickens with YOLOv5 on a Raspberry Pi 5. Final-year team project, tested on my own farm. | [Video](https://youtu.be/hFM8OZQFCnQ) |

## Publications

- **LLM-Based Generalizable Hierarchical Task Planning and Execution for Heterogeneous Robot Teams with Event-Driven Replanning.** Under review at *Frontiers in Robotics and AI*. [arXiv](https://arxiv.org/abs/2511.22354)
- **Integrated Task and Kinodynamic Path Planning for Heterogeneous Multi-Robot Formations.** *ICRA 2026 Workshop (SCI-MARS)*
- **CoMuRoS: A LLM-Driven Hierarchical Architecture for Adaptive Multi-Robot Collaboration.** *IROS 2025 Workshop (LeaPRiDE)*. [Paper](https://openreview.net/forum?id=a0GqX5jGDb)

A patent application for the multi-robot coordination system is filed. This is joint work with my co-authors at IIT Gandhinagar. Full list on [my site](https://braib.github.io).

## Robots

| ![Unitree Go2](images/go2.png) | [![LeKiwi](images/lekiwi.png)](https://github.com/braib/lekiwi) | [![Kaya](images/kaya.png)](https://github.com/braib/kaya) |
|:--:|:--:|:--:|
| **Unitree Go2**<br>Position control on the real robot | [**LeKiwi**](https://github.com/braib/lekiwi)<br>Omni base with a 6-joint arm | [**Kaya**](https://github.com/braib/kaya)<br>Three-wheel omni robot |
| [![Mobile manipulator](images/mobile_manipulator.png)](https://github.com/braib/mobile_manipulator) | [![X3 UAV](images/x3_uav.png)](https://github.com/braib/x3_uav) | ![Hexapod](images/hexapod_render.png) |
| [**Mobile manipulator**](https://github.com/braib/mobile_manipulator)<br>6-joint arm on a wheeled base | [**X3 UAV**](https://github.com/braib/x3_uav)<br>Quadcopter with depth cameras | **Hexapod**<br>Walks on 4 or 6 legs |

Also: [omni_wheel_controller](https://github.com/braib/omni_wheel_controller), a `ros2_control` plugin for robots with three or more omni wheels. It drives a real LeKiwi, and Kaya in simulation.

Tool: [lerobot_dataset_modification](https://github.com/braib/lerobot_dataset_modification), scripts to merge and convert LeRobot datasets.

## Tech stack

- **Robotics:** ROS 2, ros2_control, Nav2, MoveIt 2
- **Simulation and learning:** Gazebo Sim, MuJoCo
- **Programming:** Python, C++, OpenCV, Docker, Git, Linux
- **Hardware:** NVIDIA Jetson, Raspberry Pi, ESP32, Arduino
- **CAD:** SolidWorks, Fusion 360
