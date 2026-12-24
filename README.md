# AASHISH VENKATAKRISHNAN

### Electronics & Communication Engineering | Data Science | Applied Research

![PES University](https://img.shields.io/badge/PES%20University-B.Tech%20ECE-003B70?style=flat-square)
![IIT Madras](https://img.shields.io/badge/IIT%20Madras-BS%20Data%20Science-0B2239?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Cryptography%20%7C%20Hardware%20%7C%20Intelligent%20Systems-087E9B?style=flat-square)

> Exploring the intersection of cryptography, digital hardware, software engineering and autonomous systems.

## About Me

I'm an Electronics and Communication Engineering undergraduate at **PES University, Bengaluru**, also pursuing the **BS in Data Science and Applications at IIT Madras**.

My technical interests span lightweight cryptography, FPGA architecture, embedded systems, machine learning and autonomous robotics. I enjoy working across the software-hardware boundary, translating mathematical and computational concepts into practical implementations.

## Research Interests

- Lightweight Cryptography and Hardware Security
- FPGA Architecture and RTL Design
- Lattice-Based Cryptography
- Machine Learning and Data Science
- Autonomous Robotics and Navigation
- Embedded Systems and Hardware-Software Co-design

---

## Featured Projects

### 01 / AUM-ASCON — Lightweight Encryption Architecture

**Capstone Project | Python, C, SystemVerilog, Vivado, Verilator**

An experimental modification of the ASCON authenticated-encryption cipher, replacing its original substitution layer with a chaotic 5-bit AUM S-box.

**Implementation and analysis:**
- Developed Python and C reference models alongside an RTL implementation.
- Designed a 320-bit state architecture with 64 parallel S-boxes.
- Evaluated S-box properties, including differential uniformity and algebraic degree.
- Implemented a C S-box backend to reduce software performance overhead.
- Developed and verified the hardware design using Verilator.

**Experimental results:**
- Differential uniformity improved from 8 to 6.
- Algebraic degree increased from 2 to 4.
- Artix-7 FPGA implementation used approximately 1,057–1,134 LUTs, compared with 2,574 LUTs for the reference core.
- Met a 100 MHz target.
- C backend reduced software slowdown relative to vanilla ASCON from 8.4–16.4× to 1.2–2.3×.

These are implementation-specific and S-box-level results, not a claim of proven full-cipher security.

**Technologies:** Python · C · SystemVerilog · Vivado · Verilator · FPGA

---

### 02 / Examination Management Portal

**IIT Madras — Modern Application Development I**

A three-role web application for managing viva and practical examination scheduling, booking and evaluation.

**Implementation:**
- Built using Flask MVC architecture with four blueprints.
- Designed a 10-table SQLite database schema and 44 Jinja2 templates.
- Implemented Admin, Examiner and Student roles.
- Developed a five-stage examination lifecycle.
- Added transactional seat counting, duplicate-booking prevention and scheduling clash checks.
- Implemented Flask-Login authentication, Werkzeug password hashing and role-based authorization.
- Developed rubric-based evaluation and five session-protected JSON API endpoints.

**Testing:** All eight core rule tests covering access control, overbooking and deadlines passed.

**Technologies:** Python · Flask · Flask-SQLAlchemy · SQLite · Jinja2 · Bootstrap · Flask-Login

[Explore the Examination Management Portal repository](https://github.com/aash1sh-code/Exam-management-portal-app)

---

### 03 / NTRU-Style Polynomial Inversion for Lattice-Based Cryptography

**Python · NumPy · Matplotlib**

Implemented modular polynomial inversion in the ring:

`Zq[x] / (x^N - 1)`

The project explores the polynomial arithmetic underlying NTRU-style lattice-based cryptography.

**Implementation:**
- Replaced an O(2^N) brute-force search with a polynomial-time GF(2) Extended Euclidean Algorithm.
- Developed GF(2) polynomial arithmetic primitives.
- Extended feasible inversion from N ≤ 10 to N = 1024.
- Benchmarked runtime across seven polynomial sizes.
- Validated computed inverses through ring multiplication.

**Technologies:** Python · NumPy · Matplotlib · Polynomial Arithmetic · GF(2)

---

### 04 / A* Path Planning for Autonomous UAV Navigation

**ROS 2 · PX4 · Gazebo · Micro XRCE-DDS**

An autonomous navigation project focused on collision-free path planning and simulated UAV control.

**Implementation:**
- Implemented A* search over Gazebo occupancy grids.
- Computed shortest collision-free paths.
- Converted paths into waypoints for the ROS 2 OFFBOARD control pipeline.
- Integrated TrajectorySetpoint commands with a simulated PX4 UAV.
- Validated dynamic obstacle avoidance with real-time path recomputation.

**Technologies:** ROS 2 · PX4 Autopilot · Gazebo · Micro XRCE-DDS · A*

[Explore the Autonomous Drone Navigation repository](https://github.com/aash1sh-code/Autonomous-Drone-Navigation)

---

## Technical Toolkit

| Domain | Technologies |
|---|---|
| Programming | Python, C, SQL |
| Hardware Design | SystemVerilog, Verilog, Xilinx Vivado, Artix-7 FPGA, Verilator |
| Software Development | Flask, Flask-SQLAlchemy, Flask-Login, Jinja2, Bootstrap |
| Data Science | NumPy, Matplotlib, Scikit-learn |
| Databases & Testing | SQLite, pytest |
| Robotics | ROS 2, PX4 Autopilot, Gazebo, Micro XRCE-DDS |
| Cryptography | ASCON, AEAD, NTRU-style polynomial arithmetic, S-box analysis |
| Engineering Concepts | RTL Design, FSMs, FPGA Synthesis, Static Timing Analysis, REST APIs, MVC, GF(2) Arithmetic |

---

## Education

### PES University — Bengaluru, India

**B.Tech in Electronics and Communication Engineering**

August 2023 – 2027 (Expected)

### Indian Institute of Technology Madras — Online

**BS in Data Science and Applications**

2023 – Present

- Foundation Level: Completed
- Diploma Level: In Progress

**Relevant Coursework**
- Machine Learning Foundations
- Machine Learning Techniques
- Business Data Management
- Database Management Systems
- Modern Application Development I

---

## GitHub Analytics

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=aash1sh-code&show_icons=true&hide_border=true&bg_color=0D1117&title_color=22D3EE&text_color=C9D1D9&icon_color=38BDF8)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=aash1sh-code&layout=compact&hide_border=true&bg_color=0D1117&title_color=22D3EE&text_color=C9D1D9)

---

## Areas of Interest

- **RF Chip Design:** Radio-frequency integrated circuits, RF architectures and semiconductor design.
- **Machine Learning:** ML algorithms, model development and practical applications of machine learning.
- **FPGA & Side-Channel Analysis:** FPGA-based hardware design, RTL optimisation, hardware security and side-channel analysis.
- **UAVs & Autonomous Systems:** Drone development, PX4, ROS 2, autonomous navigation and path-planning algorithms.

---

## Connect

[![GitHub](https://img.shields.io/badge/GitHub-aash1sh--code-181717?style=flat-square&logo=github)](https://github.com/aash1sh-code)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aashish_Venkatakrishnan-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/aashish-venkatakrishnan-b977aa377/)

[![Email](https://img.shields.io/badge/Email-Contact_Me-0891B2?style=flat-square&logo=gmail)](mailto:aashish.venkatakrishnan@gmail.com)

---

*Building at the intersection of secure computation, digital hardware, intelligent systems and software engineering.*
