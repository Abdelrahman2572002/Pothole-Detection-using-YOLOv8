🚀 Overview
This project focuses on detecting potholes in road images using a fine-tuned YOLOv8 object detection model. The pipeline includes dataset preparation, training, evaluation, and visualization of predictions.
🧠 Features
Custom dataset preparation (image-label pairing)
Train/validation split (80/20)
Fine-tuning YOLOv8 pre-trained model
Model evaluation using mAP, precision, recall
Visualization of predictions with bounding boxes
⚙️ Training
Model: YOLOv8n
Image size: 640
Epochs: 20
Batch size: 16
📊 Evaluation Metrics
mAP@50
mAP@50–95
Precision
Recall
📸 Results

The model successfully detects potholes in road images and draws bounding boxes with confidence scores.
🛠 Tech Stack
Python
PyTorch
Ultralytics YOLOv8
OpenCV
Matplotlib
