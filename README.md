# 🚀 Embedded Systems & Robotics Software Roadmap

A comprehensive, bottom-up engineering roadmap designed to take a developer from **Bare-Metal C and 8-bit Microcontrollers** to **32-bit ARM Architectures, Real-Time Operating Systems (RTOS), Control Theory, and Autonomous Robotics (ROS 2)**.

---

## 🗺️ Learning Architecture Overview

```text
[Phase 1: C & Bare-Metal AVR] 
        │
        ▼
[Phase 2: Modern C++, Python & Linux] 
        │
        ▼
[Phase 3: ARM Cortex-M (STM32), FreeRTOS & Edge IoT] 
        │
        ▼
[Phase 4: System Modeling & Control Engineering (MATLAB/PID)] 
        │
        ▼
[Phase 5: Autonomous Robotics & ROS 2]
```

| Phase | Core Focus | Key Technologies & Tools |
| :--- | :--- | :--- |
| **Phase 1** | Low-Level Programming & Hardware Interfacing | `C`, `Data Structures`, `Git`, `ATmega32`, `Proteus` |
| **Phase 2** | Software Engineering & Robotics Tooling | `Modern C++`, `Python`, `Linux (Ubuntu)`, `CMake` |
| **Phase 3** | Industrial MCUs, Concurrency & Connectivity | `STM32`, `ARM Cortex-M`, `FreeRTOS`, `ESP32`, `MQTT` |
| **Phase 4** | Mathematical Modeling & Closed-Loop Control | `MATLAB`, `Simulink`, `Discrete PID`, `Kalman Filter` |
| **Phase 5** | Autonomous Navigation & Middleware | `ROS 2`, `Gazebo / CoppeliaSim`, `SLAM`, `micro-ROS` |

---

## 📌 Phase 1: Embedded C & Bare-Metal Microcontrollers (AVR)
> **Goal:** Understand how software interacts directly with hardware registers and build modular, layered firmware (`MCAL` / `HAL` / `APP`) without relying on ready-made libraries.

### 1.1 Embedded C Mastery
- [ ] Review core syntax, functions, arrays, and strings
- [ ] Deep dive into **Pointers** (Pointer arithmetic, Double pointers, and **Function Pointers** for callbacks)
- [ ] Understand **Memory Layout** (`Stack`, `Heap`, `.bss`, `.data`, `.rodata`)
- [ ] Master **Bitwise Operations** and bit-masking techniques
- [ ] Understand hardware-critical keywords (`volatile`, `static`, `const`, `extern`) and Preprocessor Directives

### 1.2 Data Structures & Algorithms (in C)
- [ ] Implement **Circular Queue / Ring Buffer** (essential for lossless UART/communication buffers)
- [ ] Implement **Stack** and **Linked Lists**
- [ ] Fundamental Searching & Sorting algorithms
- [ ] Introduction to **Graphs & Grid Representation** (foundation for maze-solving algorithms like Flood-Fill)

### 1.3 Version Control & Collaboration
- [ ] Command-line **Git** fundamentals (`init`, `add`, `commit`, `status`, `log`)
- [ ] Working with remote repositories on **GitHub** (`push`, `pull`, `clone`)
- [ ] Branching strategies, Pull Requests, and resolving Merge Conflicts

### 1.4 ATmega32 Bare-Metal Drivers (Layered Architecture)
- [ ] **MCAL (Microcontroller Abstraction Layer):**
  - [ ] `DIO` (Digital Input/Output)
  - [ ] `EXTI` (External Interrupts & Vector Table)
  - [ ] `ADC` (Analog-to-Digital Conversion)
  - [ ] `Timers & PWM` (Normal mode, CTC, Fast PWM, and Input Capture Unit `ICU`)
  - [ ] Communication Protocols: `UART`, `SPI`, and `I2C (TWI)`
- [ ] **HAL (Hardware Abstraction Layer):**
  - [ ] Basic I/O: LEDs, Push Buttons, 7-Segment Displays, 4x4 Keypad, 16x2 Character LCD
  - [ ] Actuators: DC Motors (H-Bridge), Stepper Motors, Servo Motors
  - [ ] Sensors: Ultrasonic (HC-SR04), IR Sensors, LM35, IMU (MPU6050)

---

## 📌 Phase 2: Modern Programming Languages & Linux Environment
> **Goal:** Transition from procedural C to Object-Oriented Programming (OOP) and master the development environment used in advanced robotics.

### 2.1 Modern C++ (C++14 / C++17)
- [ ] Object-Oriented Programming (`Classes`, `Encapsulation`, `Inheritance`, `Polymorphism`) applied to hardware drivers
- [ ] Standard Template Library (**STL**): `std::vector`, `std::map`, `std::queue`, `std::array`
- [ ] Modern memory management (`Smart Pointers`: `unique_ptr`, `shared_ptr`) and References
- [ ] Templates and Lambda expressions

### 2.2 Python for Robotics & Data Analysis
- [ ] Python core syntax, data structures, and OOP
- [ ] Hardware-PC interfacing using `PySerial`
- [ ] Real-time data visualization and trajectory plotting using `Matplotlib` and `NumPy`

### 2.3 Linux (Ubuntu) & Build Systems
- [ ] Navigating the Linux filesystem and mastering the Terminal
- [ ] File permissions, processes, and writing basic **Bash Scripts**
- [ ] Understanding compilation toolchains and build automation with `Make` and `CMake`

---

## 📌 Phase 3: 32-Bit Microcontrollers, RTOS & Edge IoT
> **Goal:** Scale up from 8-bit educational MCUs to 32-bit industrial processors (ARM Cortex-M), manage concurrent tasks deterministically, and connect devices over networks.

### 3.1 ARM Cortex-M Architecture & STM32
- [ ] 8-bit vs. 32-bit architecture fundamentals and memory-mapped peripherals
- [ ] `NVIC` (Nested Vectored Interrupt Controller) and exception handling
- [ ] `RCC` (Reset and Clock Control) and configuring the Clock Tree
- [ ] `DMA` (Direct Memory Access) for high-speed peripheral-to-memory data transfers
- [ ] Developing on **STM32** (Blue Pill / Black Pill) using `STM32CubeIDE` (`HAL` & `LL` drivers)

### 3.2 Real-Time Operating Systems (FreeRTOS)
- [ ] Limitations of Super-Loop (`while(1)`) architectures in complex robotics
- [ ] Tasks, Task States, Priorities, and Context Switching
- [ ] Preemptive vs. Cooperative Scheduling
- [ ] Inter-Task Communication & Synchronization: `Queues`, `Binary/Counting Semaphores`, and `Mutexes` (solving Priority Inversion)
- [ ] Software Timers and Interrupt Management within an RTOS

### 3.3 Connectivity & Edge IoT
- [ ] Developing on **ESP32** (Dual-core architecture with built-in FreeRTOS)
- [ ] Wireless protocols: `Wi-Fi` and `BLE` (Bluetooth Low Energy)
- [ ] Lightweight messaging with **MQTT** for remote telemetry and robot monitoring dashboards

---

## 📌 Phase 4: Mathematical Modeling & Control Engineering
> **Goal:** Move beyond open-loop commands ("turn motor on") to mathematically modeled, closed-loop feedback control for high-precision motion.

### 4.1 MATLAB & Simulink Fundamentals
- [ ] Matrix operations, scripting, and data plotting in **MATLAB**
- [ ] Building block-diagram simulations for dynamic systems in **Simulink**

### 4.2 System Modeling
- [ ] Deriving mathematical models (`Transfer Functions` & `State-Space`) for DC Motors and mechanical systems
- [ ] Simulating transient response, steady-state error, and system stability

### 4.3 Digital Control & Sensor Fusion
- [ ] Open-Loop vs. Closed-Loop feedback systems
- [ ] **PID Controller:** Understanding $K_p$, $K_i$, and $K_d$ effects, tuning methods, and anti-windup
- [ ] Implementing **Discrete PID** in C/C++ on STM32 using Quadrature **Encoders** for wheel velocity and position control
- [ ] **Sensor Fusion:** Implementing `Complementary Filters` and `Kalman Filters` to fuse Accelerometer and Gyroscope (IMU) data

---

## 📌 Phase 5: Robotics Software & Autonomous Systems (ROS 2)
> **Goal:** Build intelligent, autonomous mobile robots capable of perception, mapping, localization, and path planning.

### 5.1 ROS 2 (Robot Operating System) Core
- [ ] Distributed architecture: `Nodes`, `Topics`, `Services`, `Actions`, and `Parameters`
- [ ] Writing ROS 2 packages in both **C++ (`rclcpp`)** and **Python (`rclpy`)**
- [ ] Robot modeling using `URDF` / `Xacro` and coordinate frame transformations with `TF2`
- [ ] Debugging and visualization with `RViz2` and `rqt`

### 5.2 Physics & Sensor Simulation
- [ ] Simulating differential-drive and omni-directional robots in **Gazebo** or **CoppeliaSim**
- [ ] Integrating virtual sensors (`2D/3D LiDAR`, `Depth Cameras`, `IMU`, `Odometry`)

### 5.3 Mobile Robotics & Navigation Algorithms
- [ ] **Robot Kinematics:** Forward and Inverse Kinematics (Differential Drive, Omni-wheel, Mecanum)
- [ ] **Localization & SLAM:** Odometry fusion (`EKF`) and Simultaneous Localization and Mapping (`SLAM Toolbox`)
- [ ] **Path Planning & Obstacle Avoidance:** Global planners (`A*`, `Dijkstra`) and local planners (`DWA` / `Nav2` stack)

Project reference: [BotsTest](https://botstest.com/) has a [mapping and localization roadmap](https://botstest.com/roadmaps/build/navigation-mapping-localization/) with checks for map quality, repeated navigation runs, and route recovery.

### 5.4 Embedded-to-ROS Bridge (micro-ROS)
- [ ] Bridging low-level real-time hardware (`STM32` / `ESP32` running FreeRTOS) with high-level compute (`Raspberry Pi` / `NVIDIA Jetson` running ROS 2) via **micro-ROS**
