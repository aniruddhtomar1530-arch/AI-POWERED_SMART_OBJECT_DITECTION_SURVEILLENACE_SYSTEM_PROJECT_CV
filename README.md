Interactive Python computer-vision & smart-surveillance prototype: nine CV techniques (image processing, YOLO detection, tracking, motion, optical flow, OCR) in one CLI (main.py) with live dashboards and saved artifacts.

Computer Vision Pipeline & Surveillance DashboardA modular OpenCV and PyTorch toolkit integrating traditional image processing, feature extraction, deep-learning object detection/tracking, and optical character recognition (OCR).FeaturesImage Laboratory:Standard pre-processing: resizing, grayscale conversion, and histogram equalization.Edge detection via Canny.Otsu automated thresholding and connected component analysis.Feature descriptors: Histogram of Oriented Gradients (HOG) and Local Binary Patterns (LBP).Haar Cascade facial detection.Generates a 3x3 Matplotlib visualization dashboard.Object Detection:Real-time inference using Ultralytics YOLO (yolo11n.pt).Class prediction, confidence scoring, and annotated bounding boxes.Surveillance & Video Analytics:Background subtraction using MOG2 (cv2.createBackgroundSubtractorMOG2).Motion contour localization.Dense optical flow via Gunnar Farnebäck's algorithm mapped to HSV color space.Multi-object tracking with ByteTrack integration.4-panel real-time surveillance dashboard exported to MP4.Optical Character Recognition (OCR):Tesseract OCR engine integration with Otsu binarization preprocessing.Operates on standalone static images or periodically sampled video streams.Directory StructurePlaintext.
├── inputs/
│   ├── astronaut.jpg
│   ├── cat.jpg
│   ├── motion_demo.mp4
│   └── ocr_sign.png
├── outputs/
│   ├── image_dashboard.png
│   ├── objects.jpg
│   ├── processed_video.mp4
│   ├── ocr.txt
│   └── video_ocr.txt
├── main.py
└── README.md
Prerequisites & Installation1. System Dependencies (Tesseract OCR)Linux (Ubuntu/Debian):Bashsudo apt-get update
sudo apt-get install tesseract-ocr
macOS:Bashbrew install tesseract
Windows:Download and install the binary from UB-Mannheim.Ensure the install path is C:\Program Files\Tesseract-OCR\tesseract.exe or set the environment variable:DOSsetx TESSERACT_CMD "C:\Program Files\Tesseract-OCR\tesseract.exe"
2. Python PackagesInstall required dependencies via pip:Bashpip install opencv-python numpy matplotlib scikit-image pytesseract ultralytics
UsageRun the main execution script:Bashpython main.py
Menu OptionsOptionModuleDescriptionOutput Artifact1Image LaboratoryRuns filters, descriptors (HOG/LBP), and Haar face detection.outputs/image_dashboard.png2YOLO DetectionDetects objects on an image with confidence scores.outputs/objects.jpg3Video AnalyticsProcesses video/webcam with MOG2, optical flow, tracking, and OCR.outputs/processed_video.mp4outputs/video_ocr.txt4OCRExtracts plain text from an image.outputs/ocr.txt0ExitTerminates execution.—
