# Hi, I'm Manav 👋

I build things that see and move: **computer vision + Arduino robotics**.

## 🔧 What I work with

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?logo=arduino&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?logo=ultralytics&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white)

## 🚀 Projects

### [🎈 Balloon Tracking Camera](https://github.com/manavv5647-rgb/balloon-tracking-camera)

A pan-tilt camera that finds a black balloon and turns to keep it centred as it
moves around the room.

- **Vision:** classical OpenCV detector + a custom-trained YOLO model on the Apple-silicon GPU
- **Tracking:** state machine with a Kalman filter, speed and angle limits
- **Hardware:** Arduino Uno firmware driving two servos, with a hardware stop button and safety timeout
- **Simulator** to test everything without hardware, plus tools to capture, label and train on your own photos
- **Tested:** 87 Python tests and firmware checks compiled and run on the computer

![Balloon Tracking Camera simulator](https://raw.githubusercontent.com/manavv5647-rgb/balloon-tracking-camera/main/docs/images/simulator.png)

### [⚖️ Balance Bot](https://github.com/manavv5647-rgb/balance-bot)

An open-source two-wheeled self-balancing robot for Arduino, with a physics
simulator. The same balance code runs on the robot, in the simulator and in the tests.

- **Control:** complementary filter + PID + a speed loop that works without wheel encoders
- **Simulator:** wheeled inverted pendulum with motor lag, dead zone and a noisy sensor
- **Tools:** live tuning over USB, live graphs, settings saved to EEPROM
- **Tested:** 107 firmware checks (incl. 9 simulated robots) and 48 Python tests
- Contributions welcome: see the ideas list in the README

![Balance Bot simulation](https://raw.githubusercontent.com/manavv5647-rgb/balance-bot/main/docs/images/simulation.png)

## 🌱 Right now

- Building and tuning the balloon camera hardware
- Building the balance bot and comparing it with the simulator
- Learning more about computer vision, control systems and embedded systems

---

⭐ If a project helps you, a star is always appreciated.
