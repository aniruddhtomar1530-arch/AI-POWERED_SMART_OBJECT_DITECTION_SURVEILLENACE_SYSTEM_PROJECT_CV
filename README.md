# Computer Vision & Surveillance Pipeline

A complete computer vision toolkit and unified 12-panel real-time surveillance dashboard built with OpenCV, scikit-image, Ultralytics YOLO, and Tesseract OCR.

---

## Overview

This repository provides image processing, feature extraction, object detection, motion analysis, tracking, and optical character recognition (OCR) across modular scripts and an all-in-one unified video dashboard.

### Core Capabilities

- **Classical Image Processing:** Grayscale mapping, histogram equalization, Canny edge detection, and Otsu thresholding with connected component segmentation.
- **Feature Descriptors:** Visualized Histogram of Oriented Gradients (HOG) and Uniform Local Binary Patterns (LBP).
- **Face & Object Detection:** Haar Cascade frontal face detection and real-time YOLO (`yolo11n.pt`) object localization with confidence scoring.
- **Motion & Surveillance Analytics:** MOG2 background subtraction with contour filtering, Gunnar Farnebäck dense optical flow (HSV color mapping), and multi-object tracking via ByteTrack.
- **Optical Character Recognition (OCR):** Tesseract OCR pipeline with Otsu binarization for text recognition from images and periodic video stream sampling.

---

## 12-Panel Real-Time Dashboard

The all-in-one mode downsamples the stream into twelve $480 \times 270$ sub-panels and renders a unified $1920 \times 1080$ analytical canvas:

| Panel | Stream Name | Method / Description |
| :---: | :--- | :--- |
| **1** | **Grayscale** | Direct single-channel luminance extraction (`cv2.COLOR_BGR2GRAY`). |
| **2** | **Histogram Equalized** | Global contrast enhancement via `cv2.equalizeHist`. |
| **3** | **Canny Edges** | Multi-stage edge detection (thresholds 70 and 150). |
| **4** | **Otsu Segmentation** | Adaptive thresholding combined with connected components labeling. |
| **5** | **HOG Descriptors** | Visualized gradient orientations ($16\times16$ cell, $2\times2$ block). |
| **6** | **Uniform LBP** | Texture descriptor mapping using radius 1 and 8 sampling points. |
| **7** | **Haar Face Detection** | Multi-scale bounding box detection for frontal human faces. |
| **8** | **MOG2 Motion** | Moving foreground contour localization with minimum area filtering. |
| **9** | **Foreground Mask** | Raw binary foreground probability mask output from MOG2. |
| **10** | **Optical Flow (HSV)** | Dense Farnebäck optical flow mapped to HSV angle and magnitude. |
| **11** | **YOLO Tracking** | Ultralytics YOLO object detection with persistent ByteTrack tracking. |
| **12** | **Otsu + OCR Stream** | Periodically sampled text extraction superimposed onto the binary mask. |

---

## Directory Structure

```text
.
├── inputs/
│   ├── astronaut.jpg
│   ├── cat.jpg
│   ├── motion_demo.mp4
│   └── ocr_sign.png
├── outputs/
│   ├── all_in_one_output.mp4
│   ├── image_dashboard.png
│   ├── objects.jpg
│   ├── processed_video.mp4
│   ├── ocr.txt
│   └── video_ocr.txt
├── all_in_one.py
├── main.py
└── README.md
