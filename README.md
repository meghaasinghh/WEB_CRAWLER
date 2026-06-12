# 🕷️ WEB_CRAWLER — Quadruped Robotic Desk Companion

> Not every spider is meant to scare you.

WEB_CRAWLER is a quadruped robotic desk companion powered by
12 synchronized servo agents and one universal controller.
It roams safely, reacts to obstacles, expresses emotions
through gestures, and brings personality into robotics.

![C++](https://img.shields.io/badge/Language-C%2B%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-Arduino-teal)

---

## 🤖 What is WEB_CRAWLER?

WEB_CRAWLER (Pet-Bot 4) is a desktop spider robot that:
- 🦿 Walks using 12 synchronized servo motors
- 🚧 Avoids obstacles automatically
- 💙 Expresses emotions through body gestures
- 📡 Can be controlled via Bluetooth
- 🖐️ Performs hand-shake and wave gestures

---

## 📁 Project Structure

WEB_CRAWLER/

├── 3D PRINT/                          # 3D printable parts files

├── Basic-repetitive-movements-hand-shake-in-front/   # Handshake gestures

├── Bluetooth-controlling-spider-robot-Robot/          # Bluetooth control code

├── Obstacle_Avoiding_Spider_Robot_hand-wave-fr.../   # Obstacle avoidance

├── Servo_Callibration/                # Servo motor calibration

├── Adafruit-GFX-Library-master.zip    # Display library

├── flexitimer2-master.zip             # Timer library

└── README.md                          # Documentation

---

## 🛠️ Hardware Requirements

| Component | Quantity |
|-----------|----------|
| Arduino (Uno/Mega) | 1 |
| Servo Motors (MG996R) | 12 |
| Bluetooth Module (HC-05) | 1 |
| Power Supply (7.4V LiPo) | 1 |
| 3D Printed Body Parts | Multiple |

---

## ⚙️ Software Requirements

- Arduino IDE (1.8.x or later)
- Adafruit GFX Library (included in repo)
- FlexiTimer2 Library (included in repo)

---

## 🚀 Getting Started

### Step 1: Clone the repository
```bash
git clone https://github.com/baboorivaman-dotcom/WEB_CRAWLER.git
```

### Step 2: Install Libraries
1. Open Arduino IDE
2. Go to **Sketch → Include Library → Add .ZIP Library**
3. Add `Adafruit-GFX-Library-master.zip`
4. Add `flexitimer2-master.zip`

### Step 3: Calibrate Servos
1. Open the `Servo_Callibration/` folder
2. Upload the calibration sketch to your Arduino
3. Adjust servo positions as needed

### Step 4: Upload Main Code
1. Choose the feature you want (Bluetooth/Obstacle Avoiding/Gestures)
2. Open the corresponding folder
3. Upload the `.ino` file to your Arduino

### Step 5: Power On
- Connect your 7.4V power supply
- WEB_CRAWLER will initialize and start moving!

---

## 🎮 Features & Modes

| Mode | Description |
|------|-------------|
| Basic Movement | Repetitive walking patterns |
| Bluetooth Control | Control via smartphone app |
| Obstacle Avoidance | Auto-detects and avoids objects |
| Gesture Mode | Handshake and wave motions |

---

## 🤝 Contributing
Contributions are welcome! Please read
[CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📜 License
This project is licensed under the MIT License —
see [LICENSE](LICENSE) for details.

## 👨‍💻 Author
**baboorivaman-dotcom** —
[GitHub Profile](https://github.com/baboorivaman-dotcom)
