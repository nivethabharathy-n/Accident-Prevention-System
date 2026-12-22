🚦 YOLO Speed Sign Detection
📌 Overview

This project implements a multi-class Speed Sign Detection system using YOLOv8.
The model detects and classifies different speed limit signs in road images using deep learning and transfer learning.

The system is trained on a custom annotated dataset and supports:

📦 Multi-class object detection

🎯 Real-time inference

📊 Performance evaluation (mAP, Precision, Recall)

🧠 Transfer learning with pretrained YOLO weights

🛠 Tech Stack

Python

YOLOv8 (Ultralytics)

PyTorch

OpenCV

Roboflow (for annotation)

Git & GitHub

📂 Project Structure
YOLO-Detection/
│
├── dataset/              # (Not pushed - ignored via .gitignore)
├── runs/                 # Training outputs (ignored)
├── train.py              # Training script (optional)
├── detect.py             # Inference script (optional)
├── data.yaml             # Dataset configuration
├── requirements.txt
└── README.md

📊 Dataset

Custom annotated Speed Sign dataset

~600 images

Multi-class (different speed limits)

Annotated using Roboflow

Exported in YOLOv8 format

Classes include:

speed_30

speed_40

speed_50

speed_60

speed_80

speed_100

🚀 Training

Install dependencies:

pip install ultralytics


Train the model:

yolo detect train model=yolov8n.pt data=data.yaml epochs=100 imgsz=640 batch=16


Training outputs are saved in:

runs/detect/train/


Best model weights:

runs/detect/train/weights/best.pt

📈 Evaluation Metrics

Model performance evaluated using:

mAP@0.5

mAP@0.5:0.95

Precision

Recall

Confusion Matrix

Validate model:

yolo detect val model=runs/detect/train/weights/best.pt data=data.yaml

🎥 Inference
🔹 On Images
yolo detect predict model=best.pt source=test/images

🔹 Real-Time Webcam Detection
yolo detect predict model=best.pt source=0


The model outputs:

Bounding boxes

Predicted speed class

Confidence score

🧠 Key Concepts Applied

Transfer Learning

Multi-class Object Detection

Anchor Auto-learning

Non-Max Suppression (NMS)

Precision-Recall Analysis

Error Analysis on Detection Failures

🔬 Future Improvements

Increase dataset size for better generalization

Implement multi-scale training

Optimize for edge deployment (ONNX/TensorRT)

Add FPS benchmarking

Integrate with traffic monitoring system

📦 Deployment Ready

The trained model can be exported to:

ONNX

TensorRT

Edge devices (Jetson Nano)

Real-time traffic monitoring systems

🎯 Use Cases

Smart Traffic Monitoring

Autonomous Driving Systems

Driver Assistance Systems (ADAS)

Road Safety AI Applications

👨‍💻 Author

Ashwin
M.Tech CSE | Computer Vision & AI Enthusiast

GitHub: https://github.com/Ashgibbs
