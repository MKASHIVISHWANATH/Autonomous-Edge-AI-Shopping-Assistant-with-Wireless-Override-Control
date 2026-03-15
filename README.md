# Dual-Processor Autonomous Target-Tracking Vehicle

A distributed edge-AI robotics project utilizing a multi-MCU architecture to achieve real-time computer vision tracking, deterministic hardware-level collision avoidance, and asynchronous wireless telemetry.

## 📋 System Architecture

This project solves the latency issues inherent in running real-time hardware polling on an OS-level computer (Raspberry Pi) by offloading critical microsecond timing tasks to a dedicated bare-metal microcontroller (Arduino).

* **High-Level Compute (Raspberry Pi 5):** Handles the V4L2 webcam stream, processes frames through an OpenCV Haar Cascade face-detection pipeline, and hosts an asynchronous Flask web server for LAN teleoperation.
* **Low-Level Co-Processor (Arduino ATmega328P):** Operates entirely dedicated to high-frequency acoustic distance polling via an HC-SR04 ultrasonic sensor. It calculates time-of-flight and transmits cleaned distance data to the Pi via USB Serial (UART).

## ✨ Key Features

* **AI Face Tracking:** Autonomously follows human targets by calculating bounding boxes and manipulating DC motor PWM duty cycles to adjust speed and heading.
* **Hardware Emergency Braking:** Overrides autonomous forward movement and manual forward/turn commands if an obstacle is detected within a 25cm threshold. 
* **Hybrid Control Interface:** Features a mobile-responsive HTML/JS web UI hosted via Flask, allowing seamless, low-latency switching between autonomous AI navigation and manual network override.
* **Multithreaded Processing:** Isolates the OpenCV video feed, the Flask web server, and the PySerial Arduino listener onto separate CPU threads to prevent frame dropping and system bottlenecks.

## 🧰 Hardware Stack

* Raspberry Pi 5 (Primary Edge Node)
* Arduino Uno / Nano (Sensor Co-Processor)
* L298N Dual H-Bridge Motor Driver
* HC-SR04 Ultrasonic Distance Sensor
* USB Web Camera
* 12V Battery Pack (Motors) & 5V Power Bank (Pi)

## 💻 Software Stack

* **Languages:** Python 3, Embedded C++
* **Libraries (Python):** `OpenCV` (cv2), `Flask`, `RPi.GPIO`, `pyserial`, `threading`
* **Video Driver:** V4L2 (Video for Linux 2)

## ⚙️ Wiring & Pinout Reference

| Component | Pin / Port | Connected To |
| :--- | :--- | :--- |
| **Arduino** | USB Port | Raspberry Pi (ttyACM0 / ttyUSB0) |
| **HC-SR04** | TRIG (Pin 9), ECHO (Pin 10) | Arduino Digital Pins |
| **HC-SR04** | VCC, GND | Arduino 5V, GND |
| **L298N** | ENA, IN1, IN2 | Pi GPIO 12, 17, 27 |
| **L298N** | ENB, IN3, IN4 | Pi GPIO 13, 22, 23 |

*(Note: The Raspberry Pi and L298N MUST share a common ground).*

## 🚀 Installation & Setup

### 1. Flash the Hardware Co-Processor
1. Connect the Arduino to your PC.
2. Open the Arduino IDE, paste the C++ code from the `arduino_sensor` folder, and upload it.
3. Disconnect from the PC and plug the Arduino directly into the Raspberry Pi's USB port.

### 2. Setup the Raspberry Pi Environment
Clone this repository to your Raspberry Pi and set up the virtual environment:
```bash
git clone [https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git](https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git)
cd YOUR-REPO-NAME
python -m venv shopping_env
source shopping_env/bin/activate
