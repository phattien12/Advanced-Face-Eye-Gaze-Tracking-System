# 🚀 Advanced Face, Eye & Gaze Tracking System

<p align="center">
  <b>Computer Vision • Face Tracking • Eye Tracking • Attention AI • MediaPipe</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OpenCV-blue?style=flat-square">
  <img src="https://img.shields.io/badge/MediaPipe-orange?style=flat-square">
  <img src="https://img.shields.io/badge/Tracking-Centroid-green?style=flat-square">
  <img src="https://img.shields.io/badge/Task-Gaze%20Estimation-red?style=flat-square">
</p>

---

## 📌 Overview

This project builds a **real-time intelligent vision system** for:

### ✨ Core Capabilities

* 👤 **Face Detection & Tracking**
* 👁️ **Eye Tracking & Blink Analysis**
* 🎯 **Gaze Estimation & Attention Scoring**
* 🧠 **Behavior Analysis (Fatigue, Focus, Fixation)**
* 🎥 **Video Processing Pipeline (Real-time + Offline)**

> ⚡ Designed for **research, surveillance, HCI, and smart monitoring systems**

---

## ⚙️ Installation

```bash id="install1"
pip install opencv-python mediapipe scipy numpy
```

---

## 🎥 Input Pipeline

```python id="input1"
from google.colab import files
uploaded = files.upload()

video_path = list(uploaded.keys())[0]
print("Video:", video_path)
```

---

## 🧠 Face Detection (MediaPipe Tasks)

```bash id="model1"
wget -O face_detector.tflite https://storage.googleapis.com/mediapipe-models/face_detector/blaze_face_short_range/float16/latest/blaze_face_short_range.tflite
```

```python id="fd1"
from mediapipe.tasks.python import vision
from mediapipe.tasks.python import BaseOptions

base_options = BaseOptions(model_asset_path='face_detector.tflite')

options = vision.FaceDetectorOptions(
    base_options=base_options
)

face_detector = vision.FaceDetector.create_from_options(options)
```

---

## 👤 Face Detection & Tracking

### ✨ Features

* Detect single face
* Detect multiple faces
* Face tracking across frames
* ID assignment
* Lost-face recovery
* Bounding box smoothing
* FPS adaptive detection
* Low-light detection (CLAHE + Gamma)
* Occlusion handling
* Partial face detection
* Profile face detection
* Face size normalization
* Confidence threshold tuning
* Landmark extraction
* Face cropping pipeline
* Face alignment & rotation correction
* Head pose estimation (yaw, pitch, roll)
* Depth estimation (approx)
* Multi-camera simulation

---

### 🔄 Centroid Tracker

```python id="tracker1"
class CentroidTracker:
    def __init__(self):
        self.nextObjectID = 0
        self.objects = {}
        self.disappeared = {}
```

---

### 🌙 Low-light Enhancement

```python id="lowlight1"
def enhance_low_light(frame):
    # CLAHE + Gamma Correction
    ...
```

---

### 🎯 Bounding Box Smoothing

```python id="smooth1"
class BoxSmoother:
    def __init__(self, alpha=0.5):
        ...
```

---

## 🧠 Landmark Detection

```bash id="model2"
wget -O face_landmarker.task https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/latest/face_landmarker.task
```

```python id="landmark1"
from mediapipe.tasks.python import vision

landmarker = vision.FaceLandmarker.create_from_options(options)
```

---

## 👁️ Eye & Gaze Tracking

### ✨ Features

* Eye detection
* Blink detection
* Blink rate calculation
* Gaze direction (left/right/up/down)
* Fixation detection
* Saccade detection
* Eye openness score (EAR)
* Eye fatigue index
* Attention estimation
* Pupil center detection
* Eye symmetry check
* Micro-expression detection (eye)
* Eye movement heatmap
* Screen attention scoring
* Reading pattern tracking
* Eye drift detection
* Eye tracking smoothing
* Noise filtering
* Multi-face gaze tracking
* Calibration-free gaze estimation

---

## 👁️ Eye Landmark Extraction

```python id="eye1"
LEFT_EYE = [33, 160, 158, 133, 153, 144]
RIGHT_EYE = [263, 387, 385, 362, 380, 373]
```

---

## 👁️ Blink Detection (EAR)

```python id="blink1"
def eye_aspect_ratio(eye):
    ...
```

---

## 🎯 Gaze Direction

```python id="gaze1"
def get_gaze_direction(eye_pts, iris_pts):
    ...
```

---

## 🧠 Fixation Detection

```python id="fix1"
def detect_fixation(gaze):
    ...
```

---

## 📊 Attention & Fatigue Analysis

* 📉 Fatigue Index (blink frequency)
* 🎯 Attention Score (eye symmetry + fatigue)
* ⚡ Saccade Detection (rapid eye movement)
* 🔥 Heatmap Visualization of gaze points

---

## 🎥 Full Video Processing Pipeline

```python id="pipeline1"
cap = cv2.VideoCapture(video_path)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # Face + Eye + Gaze pipeline
    ...
```

---

## 📊 Outputs

* 🎥 Processed video with:

  * Face bounding boxes + IDs
  * Eye landmarks
  * Blink count
  * Gaze direction
  * Attention score
  * Head pose
  * Depth estimation

* 📈 Metrics:

  * Blink count
  * Fatigue index
  * Attention score
  * Eye movement heatmap

---

## 🚀 Use Cases

* 🧑‍💻 Online learning attention tracking
* 🚗 Driver drowsiness detection
* 🧠 Human behavior analysis
* 🎮 Game interaction (eye control)
* 🏢 Smart surveillance systems

---

## 🚀 Future Improvements

* 🤖 Add deep learning gaze estimation model
* 📱 Deploy real-time app (Streamlit / Flask)
* 🎯 Multi-camera synchronization
* 🧠 Emotion recognition (facial expression)
* 📊 Dashboard analytics

---

## 📎 Notes

* Requires **GPU for real-time performance**
* Works on **Google Colab / local machine**
* MediaPipe Tasks API used (new generation)

---

<p align="center">
  ⭐ If you find this useful, give it a star!
</p>