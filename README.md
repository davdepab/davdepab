<div align="center">
  <img width="100%" src="./assets/matrix-header.svg" alt="Matrix Header Banner" />
</div>

<div data-importer="stats" align="center">
  <img src="https://raw.githubusercontent.com/davdepab/davdepab/stats-output/stats.svg?hide_title=false&hide_rank=false&show_icons=true&include_all_commits=true&count_private=true&disable_animations=false&theme=dracula&locale=en&hide_border=false&order=1" height="150" alt="stats graph"  />
  <img src="https://raw.githubusercontent.com/davdepab/davdepab/languages-output/languages.svg?locale=en&hide_title=false&layout=compact&card_width=320&langs_count=5&theme=dracula&hide_border=false&order=2" height="150" alt="languages graph"  />
</div>

###

<br />

<div align="left">
  <a href="https://github.com/davdepab">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&pause=1000&color=D946EF&vCenter=true&width=620&lines=Hi%2C+I'm+David+%F0%9F%91%8B;Robotics+Software+Engineering+%40+URJC;Autonomous+Mobile+Robotics+%26+Navigation;Robot+Perception+%26+Computer+Vision;Real-Time+Embedded+%26+Control+Systems" alt="Typing SVG" />
  </a>
</div>

I'm a 3rd-year **Robotics Software Engineering** student at Rey Juan Carlos University (URJC), focused on autonomous mobile robotics, sensor integration, and real-time embedded control.

<p align="left">
  <a href="https://www.linkedin.com/in/david-de-pablo-362947244/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:davdepab@gmail.com">
    <img src="https://img.shields.io/badge/Email-D946EF?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### Tech Stack

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-283593?style=flat-square&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### Projects & Lab Modules

#### Real-Time Embedded Systems — [P3-SETR](https://github.com/davdepab/P3-SETR)
- **[Real-Time Coffee Machine Controller](https://github.com/davdepab/P3-SETR)** — Concurrent task scheduling (`ArduinoThread`), deterministic state management, and real-time sensor/actuator interfacing on microcontroller hardware.

#### Robotics Software Architectures — [ASR](https://github.com/davdepab/ASR)
- **[P1 — ROS 2 Environment & System Introspection](https://github.com/davdepab/ASR/tree/main/P1)** — ROS 2 Jazzy workspace setup (`colcon`), Kobuki simulation, `ros2cli` node/topic analysis, RViz2 sensor visualization, and architecture diagramming.
- **[P2 — Reactive Bumper Teleoperation](https://github.com/davdepab/ASR/tree/main/P2)** — C++ ROS 2 node subscribing to `/events/bumper` with a 10 Hz control loop and runtime-tunable velocity parameters (`v`, `w`) on `/cmd_vel`.
- **[P3 — 2D/3D Target Tracking & Obstacle Avoidance](https://github.com/davdepab/ASR/tree/main/P3)** — HSV color segmentation, 3D point cloud projection, TF broadcasting, dual-PID orientation/distance tracking (1–2 m), and reactive LiDAR obstacle avoidance.
- **[P4 — Nav2 Autonomous Patrol (FSM)](https://github.com/davdepab/ASR/tree/main/P4)** — Localization and path planning with Nav2 (`navigate_to_pose`) coordinated by a Finite State Machine for autonomous waypoint patrolling.
- **[P5 — Waiter Robot Mission (Behavior Trees)](https://github.com/davdepab/ASR/tree/main/P5)** — End-to-end service mission using `BehaviorTree.CPP`, integrating Nav2 navigation, person detection, and spoken order interaction.

#### Mobile Robotics — [Robotica-movil](https://github.com/davdepab/Robotica-movil)
- **[P1 — Autonomous Vacuum Cleaner](https://github.com/davdepab/Robotica-movil/tree/main/P1)** — Online area coverage using a Finite State Machine (FSM), laser obstacle detection, and combined linear/spiral motion patterns.
- **[P2 — F1 Line Follower](https://github.com/davdepab/Robotica-movil/tree/main/P2)** — Vision-based autonomous racing using HSV color segmentation and dual PD controllers for steering and curve-adaptive velocity.
- **[P3 — Local Navigation (VFF)](https://github.com/davdepab/Robotica-movil/tree/main/P3)** — Reactive obstacle avoidance via Virtual Force Fields combining normalized waypoint attraction and inverse-square 180° LiDAR repulsion.
- **[P4 — Global Navigation (Wavefront)](https://github.com/davdepab/Robotica-movil/tree/main/P4)** — Urban path planning combining Wavefront gradient descent (`heapq`) with a BFS quadratic obstacle-proximity penalty subfield.
- **[P5 — Laser Occupancy Grid Mapping](https://github.com/davdepab/Robotica-movil/tree/main/P5)** — Real-time probabilistic mapping using log-odds updates, vectorized 360° LiDAR raytracing, and reactive warehouse exploration.

#### Sensors & Actuators — [Practicas-Sensores-y-Actuadores](https://github.com/davdepab/Practicas-Sensores-y-Actuadores)
- **[P1 — Arduino Fundamentals](https://github.com/davdepab/Practicas-Sensores-y-Actuadores/tree/main/P1)** — Digital/analog I/O configuration and microcontroller programming basics.
- **[P2 — RGB LED Control](https://github.com/davdepab/Practicas-Sensores-y-Actuadores/tree/main/P2)** — PWM signal generation and color mixing control.
- **[P3 — Push-Button Interfacing](https://github.com/davdepab/Practicas-Sensores-y-Actuadores/tree/main/P3)** — Digital input reading, pull-up/pull-down logic, and software debouncing.
- **[P4 — Rotary Encoder](https://github.com/davdepab/Practicas-Sensores-y-Actuadores/tree/main/P4)** — Quadrature pulse decoding for angular position and direction tracking.
- **[P5 — Ultrasonic Sensor](https://github.com/davdepab/Practicas-Sensores-y-Actuadores/tree/main/P5)** — Time-of-flight distance measurement and echo filtering.
- **[P6 — Reed Switch](https://github.com/davdepab/Practicas-Sensores-y-Actuadores/tree/main/P6)** — Magnetic field detection and state-change event handling.
- **[P7 — Humidity Sensor](https://github.com/davdepab/Practicas-Sensores-y-Actuadores/tree/main/P7)** — Environmental data acquisition and calibration routines.
- **[P8 — Force & Presence Sensing](https://github.com/davdepab/Practicas-Sensores-y-Actuadores/tree/main/P8)** — Analog resistance measurement and threshold-based presence detection.
- **[P9 — Servo Motor Control](https://github.com/davdepab/Practicas-Sensores-y-Actuadores/tree/main/P9)** — Closed-loop angular positioning via PWM control signals.

---

### GitHub Stats & Activity

<div align="center">
  <img height="180" src="https://streak-stats.demolab.com?user=davdepab&hide_border=true&background=00000000&ring=D946EF&fire=D946EF&currStreakLabel=D946EF&sideNums=8B949E&currStreakNum=8B949E&dates=8B949E&sideLabels=8B949E" alt="GitHub Streak" />
  <img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=davdepab&theme=radical" alt="Languages by Commit" />
</div>

<div align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=davdepab&theme=radical" alt="Profile Activity & Contributions" />
</div>

<br />

<div align="center">
  <img width="100%" src="./assets/matrix-footer.svg" alt="Matrix Footer Banner" />
</div>
