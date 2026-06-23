# MediaControl
# 🖐️ Deep Learning Based Media Control with Gesture Recognition

An intelligent, contactless media control system that uses **computer vision** and **deep learning** to let you play, pause, skip, and adjust volume with simple hand gestures — no keyboard, mouse, or voice required.

![Python](https://img.shields.io/badge/Python-3.7%2B-blue?logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange)
![TensorFlow](https://img.shields.io/badge/TensorFlow-CNN-FF6F00?logo=tensorflow)
![License](https://img.shields.io/badge/License-Academic-lightgrey)

---

## 📖 Overview

Traditional media controls — physical buttons, remotes, and voice commands — break down when your hands are busy or when the environment is noisy. **This project solves that problem** by introducing a real-time, offline, gesture-based media controller built entirely on open-source computer vision and deep learning tools.

The system uses your **webcam** to detect **21 hand landmarks** via Google's **MediaPipe** framework, processes them with **OpenCV**, classifies the resulting gesture using a hybrid **rule-based + CNN** approach, and finally executes the corresponding media command using **PyAutoGUI** — all without needing an internet connection.

It's designed to be especially useful for:
- 🍳 People multitasking — cooking, exercising, working
- ♿ Differently-abled and elderly users
- 🔒 Anyone who values privacy (100% offline, no data leaves your device)

---

## ✨ Features

- 🎯 **Real-time gesture recognition** using MediaPipe's 21-point hand landmark model
- 🧠 **Hybrid classification** — fast rule-based logic for simple gestures + CNN for nuanced ones
- 🔊 **Proportional volume control** via continuous thumb–index finger distance tracking
- 🎮 **Full media control suite** — Play, Pause, Next, Previous, Volume Up/Down, Mute
- 🌐 **Fully offline** — no cloud processing, ensuring privacy and zero network latency
- 💻 **Lightweight & low-cost** — only needs a standard webcam, runs on modest hardware
- 🔁 **Debounce logic** to prevent accidental repeated commands from hand jitter
- 🖥️ **Cross-platform compatible** media key simulation via PyAutoGUI

---

## 🏗️ System Architecture

```
┌──────────────┐    ┌──────────────────┐    ┌────────────────┐
│ Input Module │ -> │ Preprocessing    │ -> │ Classification │
│ (Webcam)     │    │ (OpenCV)         │    │ (Rule/CNN)     │
└──────────────┘    └──────────────────┘    └───────┬────────┘
                                                      │
                                                      v
                                          ┌────────────────────┐
                                          │ Gesture Mapping    │
                                          └─────────┬──────────┘
                                                     │
                                                     v
                                          ┌────────────────────┐
                                          │ Output (PyAutoGUI) │
                                          └────────────────────┘
```

**Pipeline flow:** `User Gesture → Preprocessing → Feature Extraction (MediaPipe) → Gesture Classification → Media Controller → Media Action`

The hand-landmark coordinates are normalized relative to the wrist landmark, producing a 63-dimensional feature vector (21 landmarks × 3 coordinates) that's invariant to hand size, position, and camera distance.

---

## 🛠️ Tech Stack

| Category | Tools / Libraries |
|---|---|
| Language | Python 3.7+ |
| Computer Vision | OpenCV |
| Hand Tracking | MediaPipe |
| Deep Learning | TensorFlow / Keras (CNN) |
| Automation | PyAutoGUI |
| Numerical Computing | NumPy |
| Visualization | Matplotlib, Seaborn |
| Dev Environment | Jupyter Notebook / VS Code |

---

## 🤲 Supported Gestures

| Gesture | Action |
|---|---|
| ✋ Open Palm | Play / Stop |
| ✊ Closed Fist | Play |
| 👍 Thumb Only Extended | Next Track |
| 🤙 Pinky Only Extended | Previous Track |
| 🤏 Thumb–Index Distance ↑ | Volume Up |
| 🤏 Thumb–Index Distance ↓ | Volume Down |

---

## ⚙️ Installation

### Prerequisites

- Python 3.7 or higher
- A standard webcam (HD preferred)
- Windows 10+ / Linux / macOS

### Hardware Requirements

- Processor: Intel i3 or above
- RAM: 4 GB minimum
- Disk Space: 500 GB (for dev environment + dependencies)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/karthik6702/Deeplearning-Based-Media-Control-With-Gesture-Recognition.git
cd Deeplearning-Based-Media-Control-With-Gesture-Recognition

# 2. (Recommended) Create a virtual environment
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install opencv-python mediapipe pyautogui numpy tensorflow matplotlib seaborn
```

> 💡 Tip: You can also create a `requirements.txt` with the above packages and run `pip install -r requirements.txt`.

---

## ▶️ Usage

1. Connect/enable your webcam.
2. Run the main script:

```bash
python gesture_media_control.py
```

3. A window will open showing your live webcam feed with hand landmarks overlaid.
4. Perform one of the [supported gestures](#-supported-gestures) in front of the camera.
5. Watch your media player (YouTube, Spotify, VLC, etc.) respond instantly.
6. Press **`q`** to quit the application.

---

## 🧠 How It Works

1. **Capture** — OpenCV grabs frames from the webcam in real time.
2. **Detect** — MediaPipe locates 21 key landmarks on the hand (fingertips, joints, palm).
3. **Normalize** — Landmark coordinates are converted to relative positions (anchored to the wrist) for scale and position invariance.
4. **Classify** — A rule-based check handles clear-cut gestures instantly; a CNN handles more nuanced poses.
5. **Map** — The recognized gesture label is mapped to a media command (e.g., `VOLUME_UP`).
6. **Execute** — PyAutoGUI simulates the corresponding OS-level media key event.

---

## 📊 Model Performance

| Metric | Score |
|---|---|
| Training Accuracy | ~96% |
| Validation Accuracy | 93–94% |
| Precision | 0.94 |
| Recall | 0.93 |
| F1-Score | 0.94 |

The model maintains strong performance across varied lighting conditions, with minor misclassifications occurring mainly under poor lighting, partial hand occlusion, or cluttered backgrounds.

---

## ⚠️ Limitations

- Dependent on MediaPipe's hand detection — fails if the hand is severely occluded or off-angle
- Currently supports **static gestures only** (no dynamic/motion-based gestures like swipes)
- Performance degrades under extreme lighting or heavily textured backgrounds
- Single-hand support only — no multi-hand or multi-user tracking
- Recognition accuracy is sensitive to hand distance from the camera

---

## 🚀 Future Enhancements

- 🔄 Dynamic gesture recognition using LSTMs / 3D-CNNs for motion-based commands
- 🎙️ Multimodal interaction combining gestures with voice or facial expression input
- 📱 Cross-platform deployment (Android, smart TVs, embedded/edge devices via TensorFlow Lite)
- 🏠 IoT integration (MQTT/Zigbee) for smart home control beyond media
- 🧩 Custom gesture creation tool for end users
- 📈 Explainable AI (Grad-CAM) for model interpretability
- 🔐 Anti-spoofing / liveness detection for secure gesture input

---

## 📁 Project Structure (Suggested)

```
.
├── gesture_media_control.py     # Main application script
├── model/                        # Trained CNN model files
├── dataset/                      # Gesture training/validation data
├── requirements.txt               # Python dependencies
└── README.md                      # Project documentation
```

---

## 👥 Authors

This project was developed as a B.Tech final year project in **Computer Science and Engineering (Data Science)** at **CMR Technical Campus**, JNTU Hyderabad (2025–26).

| Name | Roll Number | GitHub |
|---|---|---|
| T. Madan | 227R1A6754 | |
| B. Rajkumar | 227R1A6742 | |
| G. Karthik | 237R5A6702 | [@karthik6702](https://github.com/karthik6702) |

**Under the guidance of:** Ms. N. Soujanya, Assistant Professor, Dept. of CSE (Data Science)

---

## 📚 References

- Google Research — MediaPipe Hands: Real-Time Hand Tracking Solution
- Bradski, G. (2000). *The OpenCV Library.* Dr. Dobb's Journal of Software Tools.
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning.*
- Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012). *ImageNet Classification with Deep Convolutional Neural Networks.*
- He, K., Zhang, X., Ren, S., & Sun, J. (2016). *Deep Residual Learning for Image Recognition.*

*(See full bibliography in the project report.)*

---

## 📄 License

This project was developed for academic purposes as part of a B.Tech curriculum. Feel free to fork and build upon it for learning and research — please credit the original authors.

---

⭐ If you find this project useful, consider giving it a star on GitHub!
