# 🚗 Real-Time License Plate Detection

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Haar_Cascade-5C3EE8?logo=opencv&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A lightweight real-time vehicle license plate detection system built with **Python** and **OpenCV** using a pre-trained Haar Cascade classifier (haarcascade_russian_plate_number.xml) on live webcam video streams.

## ✨ Features
- Live webcam feed capture via OpenCV (cv2.VideoCapture(0))
- Grayscale conversion and multi-scale Haar Cascade plate localization
- Real-time bounding box visualization (q to exit cleanly)

## 🛠️ Project Structure
`	ext
Number-Plate-Detection/
├── number_plate_detection.py   # Real-time license plate detection script
├── requirements.txt            # Python dependencies
└── LICENSE                     # MIT License
`

## 🚀 Getting Started
`ash
git clone https://github.com/tabasam409/Number-Plate-Detection.git
cd Number-Plate-Detection
pip install -r requirements.txt
python number_plate_detection.py
`

## 👤 Author
**Tabasam Imdad** — [GitHub](https://github.com/tabasam409)
