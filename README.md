# CPE-432_hand_vol

## 📖 Overview
This project was created as part of **CPE-432: Digital Image Processing**.

The goal of this project is to understand the **basic of digital image processing** — live video capture, landmark/keypoint detection, geometric feature engineering, and mapping to a usable control signal.

I decided to build **comprehensive learning experience** because it combines webcam streaming, MediaPipe hand landmarks, distance-based feature design (thumb–index pinch), smoothing/filtering, and simple HCI mapping. It's a small project that lets you practice real-time performance, robustness, and CV/ML tools all at once.

---

## ✨ Features
- 🖐️ **Hand Landmark Tracking** using MediaPipe Hands.
- 🎚️ **Gesture-to-Volume Mapping** — pinch distance (thumb–index) → system volume level.
- 🎥 **Real-Time Webcam Pipeline** with OpenCV.
- 🧩 **Modular Code** via `handTrackingModule.py` for reuse and clean notebook experiments.

---

## 🧩 Flowchart
<img width="2777" height="1262" alt="FC_CPE-432_hand_vol" src="https://github.com/user-attachments/assets/111d0d03-457c-4de8-bb49-763ff7d2c727" />

---

## 📊 Results & Examples
<img width="921" height="598" alt="high_vol" src="https://github.com/user-attachments/assets/0d604ed0-80ff-4a6c-8d69-ae5b57d14569" />
<img width="808" height="576" alt="low_vol" src="https://github.com/user-attachments/assets/4534990b-9e3e-412f-b4ea-3551bd39d1b0" />

---

## 🚀 Future Improvements (DIP-focused)

- 🖐️ Use streaming mode in MediaPipe for smoother tracking.  
- 📏 Add calibration and scale-invariant distance (normalize by hand size).  
- 🔉 Apply smoothing filters and dead-zones to reduce jitter.  
- 🌙 Improve robustness with preprocessing (e.g., gamma correction, CLAHE).  
- ✌️ Extend gesture set (mute, pause/play, volume step).  
- 🧮 Try non-linear mappings for finer low-volume control.  



