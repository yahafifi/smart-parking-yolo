# 🚗 Smart Parking Detection using YOLO

An end-to-end Computer Vision project that detects **empty** and **occupied** parking spaces using YOLO and Streamlit.

---

## 📌 Project Overview

This project demonstrates how to:

- Prepare a custom dataset
- Convert annotations to YOLO format
- Train a YOLO object detection model
- Build a simple UI using Streamlit
- Perform real-time detection using a webcam

---

## 🎯 Problem Statement

Detect parking space occupancy:

- 🟢 Empty Parking Slots
- 🔴 Occupied Parking Slots

---

## 🧠 Technologies Used

- Python
- YOLO (Ultralytics)
- OpenCV
- Streamlit
- NumPy

---

## 📂 Project Structure

```
smart-parking-yolo/
│
├── app/
│   └── streamlit_app.py
│
├── models/
│   └── best.pt   # required for running the app
│
├── training/
│   └── train.py
│
├── dataset/        # (NOT uploaded to GitHub)
├── runs/           # (generated after training, NOT uploaded)
│
├── requirements.txt
├── Dockerfile
├── .gitignore
├── .dockerignore
└── README.md
```

---

## ⚙️ Installation

1. Clone the repository:

```
git clone https://github.com/yahafifi/smart-parking-yolo.git
cd smart-parking-yolo
```

2. Install dependencies:

```
pip install -r requirements.txt
```

---

## 📥 Getting the Model

This repository does NOT include training artifacts or datasets to keep it lightweight.

### Why?

- Dataset is large and unnecessary for inference
- `runs/` folder contains large training logs and checkpoints
- Keeps repository clean and fast to clone

### ✅ What you need

To run the app, you MUST have the trained model:

```
models/best.pt
```

---

### 🔽 Option 1 (Recommended)

Download the trained model and place it in:

```
models/best.pt
```

👉 Example:

```
smart-parking-yolo/
└── models/
    └── best.pt
```

---

### 🧠 Option 2 (Train it yourself)

If you want to train from scratch:

```
python training/train.py
```

After training, copy:

```
runs/parking_yolo_demo/weights/best.pt
```

to:

```
models/best.pt
```

---

## 🚀 How to Run

### ▶️ Run the Streamlit App

```
streamlit run app/streamlit_app.py
```

Open in browser:

```
http://localhost:8501
```

---

## 🧪 Features

### ✅ Image Upload Detection
- Upload parking image
- Detect empty and occupied spaces
- Display bounding boxes

### 🎥 Live Camera Detection
- Real-time detection using webcam
- Continuous frame processing
- Live statistics display

---

## 📊 Model Details

- Model: YOLOv8n (Ultralytics)
- Classes:
  - `empty`
  - `occupied`
- Dataset size: 33 images (educational demo)

---

## ⚠️ Dataset & Training Artifacts Transparency

This project intentionally **does NOT include**:

### 📂 dataset/
- Contains training images and labels
- Not uploaded to GitHub to reduce size and keep repo clean

### 📁 runs/
- Generated automatically during training
- Contains logs, checkpoints, and intermediate results
- Not included because it is large and reproducible

### ✅ Included instead:

- `models/best.pt` → final trained model used for inference

---

## 🧩 Student Task (Assignment)

Extend the application by adding:

### 🎬 Video Upload Detection

Requirements:

1. Upload `.mp4` video
2. Process frames using YOLO
3. Display detection results
4. Count empty and occupied slots
5. Save output video

---

## 🐳 Docker Usage

Build the image:

```
docker build -t smart-parking-yolo .
```

Run the container:

```
docker run -p 8501:8501 smart-parking-yolo
```

Then open:

```
http://localhost:8501
```

---

## 👨‍💻 Author

Yahia Afifi

---

## ⭐ Acknowledgment

Built using Ultralytics YOLO framework.
