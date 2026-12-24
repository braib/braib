<img src="images/header.svg" alt="Bhavish Rai B, robotics engineer at IIT Gandhinagar" width="100%">

<p align="center">
<a href="https://braib.github.io"><img src="images/badges/portfolio.svg" alt="Portfolio" height="28"></a>
<a href="https://www.linkedin.com/in/bhavish-rai-b-761421231/"><img src="images/badges/linkedin.svg" alt="LinkedIn" height="28"></a>
<a href="https://arxiv.org/abs/2511.22354"><img src="images/badges/arxiv.svg" alt="Paper on arXiv" height="28"></a>
<a href="https://comuros.github.io"><img src="images/badges/comuros.svg" alt="CoMuRoS project site" height="28"></a>
</p>

I'm a robotics engineer at the **IIT Gandhinagar Robotics Lab**, where I work on teams of robots that plan together using
language models. I connect LLM task planning and vision-language perception to ROS 2, and get it running on real
hardware: Unitree Go2, TurtleBot3, xArm and SO-101 arms.

I care about robots that don't just simulate well, but deploy reliably.

- **Now:** multi-robot task and path planning with [CoMuRoS](https://comuros.github.io)
- **On the side:** teaching a [Unitree Go2](https://github.com/braib/custom_unitree_go2) to walk and jump with reinforcement learning, and building a hexapod
- **Before:** B.E. in Robotics and Automation, Sahyadri College of Engineering and Management, Mangaluru (2021-2025)

## Selected work

<table>
<tr>
<td width="38%"><a href="https://youtu.be/9zOm0uG16YQ"><img src="images/research/comuros.jpg" alt="Mobile robots and an arm moving a ball into a box together" width="100%"></a></td>
<td>

**CoMuRoS: collaborative multi-robot system**

An LLM task manager splits a plain-language goal between different robots, and replans when something goes wrong. On real
robots: 9/10 object recoveries and 8/8 coordinated transports. Tested on 22 scenarios with 8 LLMs.

[Video](https://youtu.be/9zOm0uG16YQ) / [Paper](https://arxiv.org/abs/2511.22354) / [Website](https://comuros.github.io)

</td>
</tr>
<tr>
<td width="38%"><a href="https://youtu.be/prKxY8W90FI"><img src="images/research/tutorbot.jpg" alt="Red SO-101 robot arm picking up an object on a table" width="100%"></a></td>
<td>

**Bimanual TutorBot**

A two-armed social robot that talks students through assembly tasks, built with SO-101 arms on top of CoMuRoS.
Pick and place uses an NVIDIA GR00T VLA model fine-tuned on our own data.

[Video](https://youtu.be/prKxY8W90FI) / [VLA pick and place](https://youtu.be/eW0Lzo4yQyo)

</td>
</tr>
<tr>
<td width="38%"><a href="https://github.com/braib/vla_task"><img src="images/research/vla.jpg" alt="Top view of a robot arm with detected cubes and bowls" width="100%"></a></td>
<td>

**Language-guided pick and place**

Type "put the green cube in the blue bowl" and a simulated Franka arm does it. Gemini reads the command, GroundingDINO
finds the objects, and depth gives their 3D position in MuJoCo.

[Code](https://github.com/braib/vla_task)

</td>
</tr>
<tr>
<td width="38%"><a href="https://youtu.be/hFM8OZQFCnQ"><img src="images/research/poultry.jpg" alt="Four-wheeled robot driving among chickens on a farm" width="100%"></a></td>
<td>

**Poultry Patrol Robot**

My final-year team project: a robot that finds sick chickens with YOLOv5 on a Raspberry Pi 5 and marks them with colour.
Tested on a real farm, with mAP@50 of about 0.9.

[Video on the farm](https://youtu.be/hFM8OZQFCnQ) / [Design](https://youtu.be/U_nt_uAjus0)

</td>
</tr>
</table>

## Publications, talk and patent

- **LLM-Based Generalizable Hierarchical Task Planning and Execution for Heterogeneous Robot Teams with Event-Driven Replanning.** Full version accepted at *Frontiers in Robotics and AI*. [arXiv](https://arxiv.org/abs/2511.22354)
- **Integrated Task and Kinodynamic Path Planning for Heterogeneous Multi-Robot Formations.** *ICRA 2026 Workshop (SCI-MARS)*
- **CoMuRoS: A LLM-Driven Hierarchical Architecture for Adaptive Multi-Robot Collaboration.** *IROS 2025 Workshop (LeaPRiDE)*. [Paper](https://openreview.net/forum?id=a0GqX5jGDb)
- **Talk:** CoMuRoS at *ROSCon India 2025*, presented by Suraj Borate. [Watch](https://youtu.be/CIL2l_JLuAo)
- **Patent application:** A Multi-Robot Coordination System for Task Planning and Execution, filed 2026

Joint work with my co-authors at IIT Gandhinagar. Full author lists and more papers are on [my site](https://braib.github.io).

## Robots I build in ROS 2

<p align="center">
<a href="https://github.com/braib/custom_unitree_go2"><img src="images/cards/go2.svg" alt="Unitree Go2 learning to walk and jump" width="32%"></a>
<a href="https://github.com/braib/x3_uav"><img src="images/cards/x3_uav.svg" alt="X3 quadcopter" width="32%"></a>
<a href="https://github.com/braib/kaya"><img src="images/cards/kaya.svg" alt="Kaya: a robot with three omni wheels" width="32%"></a>
<a href="https://github.com/braib/lekiwi"><img src="images/cards/lekiwi.svg" alt="LeKiwi: omni base with a 6-joint arm" width="32%"></a>
<a href="https://github.com/braib/mobile_manipulator"><img src="images/cards/mobile_manipulator.svg" alt="UR-style arm on a differential-drive base" width="32%"></a>
<a href="https://github.com/braib/omni_wheel_controller"><img src="images/cards/omni.svg" alt="ros2_control plugin for omni wheels" width="32%"></a>
</p>

## Tools I use

<img src="images/badges/ros2.svg" alt="ROS 2" height="26">
<img src="images/badges/ros2_control.svg" alt="ros2_control" height="26">
<img src="images/badges/nav2.svg" alt="Nav2" height="26">
<img src="images/badges/moveit.svg" alt="MoveIt 2" height="26">
<img src="images/badges/gazebo.svg" alt="Gazebo Sim" height="26">
<img src="images/badges/nvidia.svg" alt="Isaac Lab" height="26">
<img src="images/badges/mujoco.svg" alt="MuJoCo" height="26">
<br>
<img src="images/badges/python.svg" alt="Python" height="26">
<img src="images/badges/cpp.svg" alt="C++" height="26">
<img src="images/badges/opencv.svg" alt="OpenCV" height="26">
<img src="images/badges/docker.svg" alt="Docker" height="26">
<img src="images/badges/git.svg" alt="Git" height="26">
<img src="images/badges/ubuntu.svg" alt="Ubuntu" height="26">
<br>
<img src="images/badges/jetson.svg" alt="NVIDIA Jetson" height="26">
<img src="images/badges/raspberrypi.svg" alt="Raspberry Pi" height="26">
<img src="images/badges/esp32.svg" alt="ESP32" height="26">
<img src="images/badges/arduino.svg" alt="Arduino" height="26">
<img src="images/badges/solidworks.svg" alt="SolidWorks" height="26">
<img src="images/badges/fusion.svg" alt="Fusion 360" height="26">
