<h1 align="center">🎨 AI Virtual Painter</h1>

<p align="center">
  <strong>Real-time computer vision drawing controlled by hand gestures</strong><br>
  Draw, erase, change colors, and resize the brush in the air using a webcam — no touchscreen, mouse, or extra hardware required.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/OpenCV-4.x-green" alt="OpenCV">
  <img src="https://img.shields.io/badge/MediaPipe-Tasks%20API-orange" alt="MediaPipe Tasks API">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License">
</p>

---

## 📌 Overview

**AI Virtual Painter** is a real-time computer-vision application that turns hand movements into drawing controls. A webcam captures the user's hands, **MediaPipe Hand Landmarker** detects up to two hands and returns 21 landmarks per hand, and lightweight geometric rules classify gestures into drawing actions.

The project focuses on practical computer-vision engineering rather than training a custom gesture model: landmark geometry is converted into interaction states, coordinates are smoothed before rendering, and the resulting strokes are composited onto a persistent canvas.

## ✨ Key Features

- 🖐️ **Real-time hand tracking** using MediaPipe Tasks API
- 🤝 **Dual-hand support** with independent state and color for each hand
- ✏️ **Air drawing** with the index finger
- 🎨 **Gesture-based color selection** from an on-screen palette
- 📏 **Pinch-to-resize brush** with continuous brush sizing
- 🧽 **Open-palm eraser**
- 🧭 **Hover-to-select UI** with timed selection
- 🧈 **Exponential moving-average smoothing** for cleaner strokes
- ✨ **Optional glow and particle effects**
- 🦴 **Toggleable hand-skeleton overlay**
- 💾 **PNG export** of drawings
- ⌨️ **Keyboard controls** for common actions

## 🧠 How It Works

```text
Webcam Frame
     ↓
OpenCV Capture + Preprocessing
     ↓
MediaPipe Hand Landmarker
     ↓
21 landmarks / hand
     ↓
Hand geometry analysis
     ↓
Gesture classification
     ↓
Draw / Select / Resize / Erase / Idle
     ↓
EMA smoothing + canvas rendering
     ↓
Live visual output
```

### 1. Hand Tracking

OpenCV captures and mirrors the webcam frame. MediaPipe's `HandLandmarker` processes the frame and provides **21 landmarks for each detected hand**, with support for up to two hands.

### 2. Geometric Gesture Recognition

The application derives finger states from landmark positions and uses simple geometric comparisons to classify gestures. No separate ML classifier is trained for gesture recognition.

| Gesture | Result |
|---|---|
| ☝️ Index finger only | Draw |
| ✌️ Index + middle finger | Select color / interact with sidebar |
| 🤏 Thumb + index pinch | Resize brush |
| 🖐️ Open palm | Erase |
| ✊ Other / inactive pose | Idle |

### 3. Stroke Smoothing

Raw fingertip coordinates can jitter between frames. The painter applies an **exponential moving average (EMA)** to the drawing point before rendering it, reducing visible jitter while keeping interaction responsive.

### 4. Dual-Hand Interaction

Each detected hand maintains its own interaction state, including selected color, brush thickness, previous point, smoothing state, hover state, and current gesture mode. This allows both hands to participate independently.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Python** | Application logic |
| **OpenCV** | Webcam capture, image processing, rendering |
| **MediaPipe Tasks API** | Hand landmark detection |
| **NumPy** | Geometry and numerical operations |

## 📂 Project Structure

```text
ai_virtual_painter/
├── ai_virtual_painter.py   # Main application loop
├── config.py               # Camera, UI, gesture and rendering configuration
├── hand_utils.py           # Landmark geometry + gesture classification
├── particles.py            # Optional glow/particle effect system
├── ui.py                   # UI drawing helpers
├── requirements.txt        # Python dependencies
├── .gitignore              # Runtime/model exclusions
├── LICENSE                 # MIT License
└── README.md               # Project documentation
```

The codebase is intentionally split into focused modules rather than keeping all application logic in one large script. In particular, `hand_utils.py` contains pure geometry/classification helpers that can be tested independently from OpenCV rendering.

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/moizaiqbal40-ops/ai_virtual_painter.git
cd ai_virtual_painter
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The project currently pins compatible major/minor ranges for OpenCV, MediaPipe, and NumPy to reduce dependency conflicts.

### 4. Download the hand model

The MediaPipe model file is intentionally **not committed to Git**. Download `hand_landmarker.task` and place it in the project root:

```text
ai_virtual_painter/
├── ai_virtual_painter.py
├── hand_landmarker.task   ← place model here
└── ...
```

The application checks for this file at startup and prints the required download command if it is missing.

### 5. Run

```bash
python ai_virtual_painter.py
```

> **Note:** This is a local webcam application. It is not designed as a browser/Vercel deployment because camera access and the OpenCV window are handled on the user's machine.

## 🎮 Controls

### Gesture Controls

| Gesture | Action |
|---|---|
| Index finger only | Draw |
| Index + middle finger | Select a color by hovering over the palette |
| Thumb + index pinch | Resize brush |
| Open palm | Erase |
| Fist / other pose | Idle |

### Keyboard Shortcuts

| Key | Action |
|---|---|
| `C` | Clear canvas |
| `G` | Toggle glow / particle effects |
| `H` | Toggle hand-skeleton overlay |
| `S` | Save current drawing as PNG |
| `Q` / `Esc` | Quit application |

## 🎨 Interaction Model

Each hand has an independent state containing:

- selected color
- brush thickness
- previous drawing point
- smoothed fingertip position
- hovered palette item
- hover start time
- current gesture mode

The default left and right hand colors are different, making simultaneous two-hand drawing easier to distinguish visually.

## 🧩 Engineering Highlights

### Landmark-based interaction

The application uses MediaPipe's detected landmarks as the low-level representation of the hand. Gesture decisions are made from relative landmark geometry instead of relying on brittle screen-coordinate rules alone.

### Responsive smoothing

`SMOOTHING_ALPHA` controls the EMA trade-off between stability and responsiveness. A lower value produces smoother movement but introduces more lag.

### State-based gestures

Gestures resolve into a small explicit state machine:

```text
              ┌──────────┐
              │   Idle   │
              └────┬─────┘
                   │
       ┌───────────┼────────────┐
       ↓           ↓            ↓
    Draw        Select       Resize
       │           │            │
       └───────────┼────────────┘
                   ↓
                 Erase
```

This keeps interaction logic understandable and makes the gesture helpers easier to isolate and improve.

## 🖼️ Screenshots / Demo

> **Screenshots intentionally left empty for now.** Add a real application screenshot or a short GIF here once the final visual capture is ready.

<!-- Example after adding assets:

![AI Virtual Painter Demo](assets/demo.gif)

![Main Interface](assets/main-interface.png)

-->

## ⚠️ Current Limitations

- Requires a webcam and local desktop execution.
- Gesture classification is rule-based and can be affected by hand orientation, lighting, occlusion, and camera quality.
- The current canvas does not provide undo/redo or layer management.
- The MediaPipe model file must be downloaded separately.
- There is currently no automated CI pipeline.

## 🚀 Future Improvements

- [ ] Shape recognition for circles, rectangles, and lines
- [ ] Undo / redo history
- [ ] Multi-layer canvas support
- [ ] More robust gesture handling across different hand orientations
- [ ] Automated unit tests for gesture-classification helpers
- [ ] GitHub Actions for linting and tests
- [ ] Optional configurable gesture mappings

## 💡 What This Project Demonstrates

This project is more than a visual demo. It demonstrates practical software-engineering concepts across the computer-vision pipeline:

- Real-time video processing
- MediaPipe landmark-based computer vision
- Geometric feature reasoning
- Gesture classification without a custom trained model
- State management for interactive systems
- Coordinate smoothing and noise reduction
- Modular Python design
- OpenCV rendering and compositing
- Dual-hand interaction handling
- Local model-asset management

## 📌 Portfolio Positioning

**AI Virtual Painter** is a strong supporting project for a Software Engineering portfolio because it shows the ability to turn a computer-vision capability into a complete interactive application — from webcam input and landmark processing to gesture logic, UI state, rendering, and file export.

It is especially useful as a visual project alongside more systems/data-oriented work such as a DSA visualizer or an NLP application.

## 📄 License

MIT License — see `LICENSE`.

## 👩‍💻 Author

**Moeeza Iqbal** — Computer Science student focused on Software Engineering and practical application development.

- GitHub: https://github.com/moizaiqbal40-ops
- LinkedIn: https://linkedin.com/in/moeeza-iqbal
