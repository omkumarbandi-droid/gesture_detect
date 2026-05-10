# gesture_detect
# ✋ Real-Time Hand Gesture Detection

A beginner-friendly Python project that uses your laptop webcam to detect hand gestures in real time.

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-4.13-green?logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10-orange)

---

## 🎯 What Does This Project Do?

It opens your webcam and detects **four hand gestures**:

| Gesture       | How to Do It                        |
| ------------- | ----------------------------------- |
| 👍 Thumbs Up  | Only thumb extended, fingers curled |
| ✌️ Peace Sign | Index + middle finger up            |
| 🖐️ Open Palm | All five fingers extended           |
| ✊ Fist        | All fingers curled into a fist      |

The app also shows:
- **Hand landmarks** drawn on your hand (21 coloured dots + connections)
- **Gesture name** on screen
- **Confidence score** for each gesture
- **FPS counter** (frames per second)
- **Left / Right hand** label and finger count

---

## 🛠️ Tech Stack

| Tool       | Purpose                          |
| ---------- | -------------------------------- |
| Python     | Programming language             |
| OpenCV     | Webcam capture & drawing on screen |
| MediaPipe  | Hand detection & landmark tracking |

---

## 📦 Step-by-Step Setup

### 1. Prerequisites

- **Python 3.8 or newer** — [Download Python](https://www.python.org/downloads/)
- A working **webcam** (built-in or USB)

To check your Python version, open a terminal and run:

```bash
python --version
```

### 2. Clone or Download This Project

```bash
# Option A: Clone with git
git clone <your-repo-url>
cd gesture_detect

# Option B: Just download the ZIP and extract it
```

### 3. (Recommended) Create a Virtual Environment

A virtual environment keeps this project's packages separate from your system Python.

```bash
# Create the environment
python -m venv venv

# Activate it
# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

This installs **OpenCV** and **MediaPipe**.

### 5. Download the Hand Landmarker Model

MediaPipe needs a pre-trained model file to detect hands. Download it by running:

```bash
python -c "import urllib.request; urllib.request.urlretrieve('https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/latest/hand_landmarker.task', 'hand_landmarker.task')"
```

This creates a file called `hand_landmarker.task` in your project folder (~12 MB).

> **Note:** If you already see `hand_landmarker.task` in the project folder, you can skip this step.

### 6. Run the App

```bash
python main.py
```

Your webcam will open and you'll see gesture detection in real time! 🎉

### 7. Quit

Press **`q`** on your keyboard to close the app.

---

## 🧠 How Does Gesture Recognition Work?

### Step 1 — Hand Detection (MediaPipe)

MediaPipe's hand model finds your hand in the webcam frame and locates **21 landmark points**:

```
        8   12  16  20       ← Fingertips
        |   |   |   |
    4   7   11  15  19
    |   6   10  14  18       ← Finger bases (PIP joints)
    3   5   9   13  17
     \  |   |   |  /
      2 \   |   / 
        1   |  
          \ | /
            0                ← Wrist
```

### Step 2 — Finger Up / Down Check

For each finger we compare the **tip** landmark to a **base** landmark:

- **Fingers (index, middle, ring, pinky):** If the tip's `y` coordinate is **above** (smaller than) the base's `y`, the finger is **up**.
- **Thumb:** Since the thumb moves sideways, we compare **`x`** coordinates instead.

### Step 3 — Pattern Matching

We check which fingers are up/down and match against known patterns:

| Gesture     | Thumb | Index | Middle | Ring | Pinky |
| ----------- | ----- | ----- | ------ | ---- | ----- |
| Thumbs Up   | ✅ Up  | ❌     | ❌      | ❌    | ❌     |
| Peace Sign  | ❌     | ✅ Up  | ✅ Up   | ❌    | ❌     |
| Open Palm   | ✅ Up  | ✅ Up  | ✅ Up   | ✅ Up | ✅ Up  |
| Fist        | ❌     | ❌     | ❌      | ❌    | ❌     |

No neural network or complex math — just simple comparisons!

---

## 📁 Project Structure

```
gesture_detect/
├── main.py                  # Main program (all the code)
├── hand_landmarker.task     # MediaPipe model file (downloaded in step 5)
├── requirements.txt         # Python packages needed
└── README.md                # This file
```

---

## 🔧 Troubleshooting

| Problem                        | Solution                                                    |
| ------------------------------ | ----------------------------------------------------------- |
| `Model file not found`         | Run the download command in Step 5 above                    |
| `Could not open webcam`        | Make sure your camera isn't used by another app (Zoom, etc) |
| `ModuleNotFoundError`          | Run `pip install -r requirements.txt` again                 |
| Slow / low FPS                 | Close other heavy apps; try reducing window size            |
| Wrong hand label (Left/Right)  | MediaPipe labels from the camera's perspective (mirrored)   |

---

## 🚀 Ideas to Extend This Project

- 🆕 Add more gestures (OK sign, rock & roll, pointing)
- 🎨 Change landmark colours based on the gesture
- 📊 Add a gesture history graph
- 🔊 Play a sound when a gesture is detected
- 💾 Save screenshots with `s` key

---

## 📜 License

This project is open source and free to use for learning purposes. Have fun! 🎓
