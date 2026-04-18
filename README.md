# Face and Eye Detection

Real-time face and eye detection using OpenCV Haar Cascade classifiers on webcam feed.

## Features
- Detects frontal faces (blue rectangle).
- Detects eyes within detected faces (red rectangles).
- Labels: 'face' and 'eye'.
- Windows webcam support via CAP_DSHOW.
- Press 'w' to exit.

## Requirements
- Python 3.x
- NumPy: `pip install numpy`
- OpenCV: `pip install opencv-python`

## Setup
1. Ensure haarcascade_frontalface_default.xml and haarcascade_eye.xml are in the project directory.
2. Grant camera permissions.

## Usage
```bash
python Face_Eye_Detection.py
```
- View detection in live window.
- Press 'w' to stop.

## Results
![Detection Result](Results.PNG)

## Troubleshooting
- Poor lighting or angle may reduce accuracy.
- If no webcam: Check device index or replace `cv2.VideoCapture(0, cv2.CAP_DSHOW)` with `cv2.VideoCapture(0)`.
- Errors: Verify OpenCV install and XML files present.

## Code Overview
See `Face_Eye_Detection.py` for implementation details.
