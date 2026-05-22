# Smart Karate Suit — Real-Time Haptic Strike Detection

A wearable engineering system that detects incoming karate strikes **before they land** and alerts a visually impaired athlete through vibration motors embedded in a haptic suit.

Built as a Year 2 capstone project at the **University of Prince Edward Island (UPEI) — Cairo Campus**.

---

## How It Works

A Kinect v2 camera tracks the attacker's skeleton at 30 fps. A trained machine learning model reads the attacker's body posture in real time and recognizes **wind-up positions** — the chambering motion that happens just before a punch or kick is thrown. When a wind-up is detected, the system sends a wireless signal to an ESP32 microcontroller worn by the defender, triggering the correct vibration motor to warn them which side the strike is coming from.

---

## System Architecture

Kinect v2 (30 fps skeleton)
│
▼
Python — MediaPipe / TensorFlow (early iterations) → Random Forest (final)
│
Wind-up class detected (L_PUNCH / R_PUNCH / L_KICK / R_KICK)
│
▼
UDP over WiFi → ESP32 microcontroller → ULN2803 motor driver → Vibration motor

## Detection Classes

| Detected Posture | Motor Triggered | Side Warned |
|-----------------|----------------|-------------|
| Left punch wind-up | Left punch motor | Defender's left |
| Right punch wind-up | Right punch motor | Defender's right |
| Left kick wind-up | Left kick motor | Defender's left |
| Right kick wind-up | Right kick motor | Defender's right |

---

## ML Pipeline

- **Early iterations:** MediaPipe pose estimation + TensorFlow neural network classifier
- **Final model:** Random Forest (400 trees, balanced class weights)
- **Input features:** 36 values — torso-normalized XYZ coordinates of 12 skeleton joints
- **Classes:** 5 (IDLE + 4 wind-up postures)
- **Confidence threshold:** 0.55 per frame, 2 consecutive frames required before alert
- **Cooldown:** 2 seconds per class to suppress repeated false alerts

---

## Hardware

| Component | Details |
|-----------|---------|
| Kinect v2 | Skeleton tracking, 30 fps, 25 joints |
| ESP32 | WiFi + UDP receiver, controls vibration motors |
| ULN2803 Darlington array | Motor driver |
| Vibration motors | 4 motors — left/right punch and kick positions |
| PC | Windows 11, Python 3.11 |

---

## Tech Stack

- Python 3.11 — `scikit-learn`, `opencv-python`, `numpy`, `socket`
- MediaPipe (pose estimation — early prototype)
- TensorFlow / Keras (neural network — early prototype)
- Arduino IDE — ESP32 firmware (C++)
- Kinect for Windows SDK 2.0

---

## Project Files

| File | Purpose |
|------|---------|
| `detect_v3.py` | Main detection script — run in production |
| `collect_v3.py` | Collect wind-up posture training data |
| `train_v3.py` | Train the Random Forest model |
| `motor_test.py` | Test individual ESP32 motors |
| `windup_model.pkl` | Trained model |

---

## Team

**UPEI Cairo Campus — Engineering Year 2 Capstone, 2024–2025**

---

## Dependencies

```bash
pip install pykinect2 opencv-python numpy scikit-learn joblib
```

Kinect v2 also requires the **Kinect for Windows SDK 2.0**.
