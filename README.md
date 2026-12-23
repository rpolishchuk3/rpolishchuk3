# Hi, I'm Robert 👋

Third-year Computing Science student at the University of Alberta. I like building systems from the ground up to understand how they work, and I'm now focused on **bringing AI into physical and industrial systems**: microcontrollers, robotics and the processes they run.

- 🎓 **Currently:** 3rd-year Computing Science (Mathematics minor), University of Alberta
- 🛩️ **UAARG:** Software & Electrical team member; firmware lead for **Fennec**, a GNSS tracking payload, from January 2027
- 🏭 **Industry:** four summers on the production floor at WIKA Instruments Canada, Edmonton
- 📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/robert-polishchuk/)

---

## 🎯 What I'm working toward

- Running AI on real hardware: sensors, microcontrollers and machines, not just notebooks
- Embedded C and firmware on STM32 and ESP32
- Using data and AI tools to improve real manufacturing and business processes

---

## 📂 Featured Projects

### 🤖 Vision-Guided Robotic Arm for Tic-Tac-Toe (team of 3)
A low-cost 6-DOF arm that plays physical tic-tac-toe against a person.
- overhead camera reads the board with ArUco markers and a homography, and verifies every move
- minimax game AI picks the robot's move; validated Teach & Replay routes drive pick-and-place
- ESP32-S3 running MicroPython drives six servos through a PCA9685 over I²C
- my part: the per-joint calibration that converts servo pulses to joint angles for the kinematic model

  🔗 https://github.com/ruslanku/vision-guided-tic-tac-toe

### 🏕️ Pitch: Campsite Lottery App (team of 6)
An Android app for reserving popular campsites through a fair lottery.
- Kotlin, Jetpack Compose, MVVM with a use-case layer, Hilt, Firebase
- automatic winner draws with WorkManager; waitlist redraws when someone declines
- unit and instrumented tests with fake repositories, delivered in sprints with pull-request reviews

  🔗 https://github.com/CMPUT301F26sirius/sirius-timewarp

### 🚗 Differential-Drive Robot: Kinematics, Calibration & Odometry
A LEGO EV3 robot that turns kinematic models into measured, real-world motion.
- generated lemniscate trajectories from real-time curvature
- calibrated effective track width after test circles traced 7% larger than commanded
- built 20 Hz encoder odometry, averaging 6.1 cm position error against ground truth

  🔗 https://github.com/rpolishchuk3/ev3-diff-drive-kinematics

### 🖥️ RIZC-CCI: 16-bit ISA Emulator
- implemented a CPU emulator in C from a given 16-bit ISA specification: fetch-decode-execute loop, register file, byte-addressable memory
- handled sign-extended PC-relative branches and added a debug build that disassembles each executed instruction

  🔗 https://github.com/rpolishchuk3/RIZC-CCI-A-16-bit-Assembly-Interpreter-in-C

### ⚙️ Float From Scratch
- implemented a specified 1/5/26-bit floating-point format in C using only integer and bitwise operations
- built IEEE 754 conversion and an FPU-style adder with normalization, subnormals and saturation

  🔗 https://github.com/rpolishchuk3/Float-From-Scratch

### 🧬 Diabetes Risk Prediction App
- trained a random forest on 100,000 records with a 9:1 class imbalance (90.8% test accuracy)
- deployed it as a Flask web app that returns a risk probability in one step

  🔗 https://github.com/rpolishchuk3/Diabetes-Prediction-Model

---

## 🛠 Tech Stack

**Languages:** C, Python, Kotlin, SQL, MATLAB, RISC-V Assembly, Bash, JavaScript

**Embedded & Hardware:** STM32 (register-level C), ESP32-S3, MicroPython, UART, I²C, PWM, Altium Designer, soldering

**Robotics & Vision:** kinematics, calibration, odometry, OpenCV, ArUco tracking

**Data & AI:** pandas, NumPy, scikit-learn, Tableau, Microsoft 365 Copilot, Claude, ChatGPT

**Tools:** Git, GitHub, Linux, GCC, Make, Android Studio

---

## 📜 Certifications

- Microsoft Applied Skills: Streamline Business Workflows with AI Chat (2026)
- Anthropic: AI Fluency, Framework and Foundations (2026)

### *Thanks for visiting!*
