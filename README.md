# 🛣️ Pothole Detection Using YOLOv8

A Computer Vision project for **automatic pothole detection in road images** using a fine-tuned **YOLOv8** object detection model.

The project covers the complete workflow from dataset preparation and model fine-tuning to evaluation and visualization of pothole predictions.

## 🚀 Project Overview

Potholes are a common road-safety and infrastructure problem. Automatically detecting them using computer vision can help support road inspection and maintenance systems.

In this project, a pretrained **YOLOv8n** model is fine-tuned on a pothole dataset to detect potholes and localize them using bounding boxes.

### Pipeline

```text
Road Images
     ↓
Dataset Preparation
     ↓
Image / Label Pairing
     ↓
Train / Validation Split
     ↓
YOLOv8 Fine-Tuning
     ↓
Model Evaluation
     ↓
Pothole Detection
     ↓
Bounding Box Visualization
```

## 🎯 Objectives

* Build an object detection model for pothole detection.
* Fine-tune a pretrained YOLOv8 model on a custom dataset.
* Evaluate detection performance using standard object detection metrics.
* Visualize detected potholes with bounding boxes and confidence scores.
* Explore the use of lightweight YOLO architectures for efficient computer vision applications.

## 🧠 Model

The project uses **YOLOv8n (Nano)** from the Ultralytics YOLO framework.

YOLOv8 is a one-stage object detection architecture designed for efficient and accurate real-time object detection.

The **YOLOv8n** variant was selected as a lightweight model suitable for experimentation and potentially resource-constrained deployment.

## ⚙️ Training Configuration

| Parameter                | Value              |
| ------------------------ | ------------------ |
| Model                    | YOLOv8n            |
| Task                     | Object Detection   |
| Image Size               | 640 × 640          |
| Epochs                   | 20                 |
| Batch Size               | 16                 |
| Train / Validation Split | 80% / 20%          |
| Framework                | Ultralytics YOLOv8 |
| Backend                  | PyTorch            |

## 📊 Evaluation

The model is evaluated using common object detection metrics:

* **Precision**
* **Recall**
* **mAP@50**
* **mAP@50–95**

These metrics provide different perspectives on the model's ability to correctly identify and localize potholes.

### Precision

Measures how many of the detected potholes are actually potholes.

### Recall

Measures how many of the potholes present in the images were successfully detected.

### mAP@50

Measures mean Average Precision using an IoU threshold of 0.50.

### mAP@50–95

Provides a stricter evaluation by averaging Average Precision across IoU thresholds from 0.50 to 0.95.

## 📸 Detection Results

The trained model successfully detects potholes in road images and produces:

* Bounding boxes around detected potholes
* Confidence scores for each detection
* Visual predictions for qualitative evaluation

Example output:

```text
Input Image
     ↓
YOLOv8 Inference
     ↓
Pothole Detection
     ↓
Bounding Box + Confidence Score
```

## 📁 Repository Structure

```text
Pothole-Detection-using-YOLOv8/
│
├── fine-tune-yolo-on-pothole-dataset.ipynb
│
└── README.md
```

### `fine-tune-yolo-on-pothole-dataset.ipynb`

The main notebook containing:

* Dataset preparation
* Image and label processing
* Train/validation split
* YOLOv8 model configuration
* Model fine-tuning
* Evaluation
* Prediction visualization

## 🛠️ Tech Stack

**Programming Language**

* Python

**Deep Learning**

* PyTorch
* YOLOv8
* Ultralytics

**Computer Vision**

* OpenCV

**Data & Visualization**

* Matplotlib

## 💻 Installation

Install the required packages:

```bash
pip install ultralytics
pip install torch torchvision
pip install opencv-python
pip install matplotlib
```

## ▶️ Usage

Clone the repository:

```bash
git clone https://github.com/Abdelrahman2572002/Pothole-Detection-using-YOLOv8.git
cd Pothole-Detection-using-YOLOv8
```

Open the notebook:

```text
fine-tune-yolo-on-pothole-dataset.ipynb
```

Run the notebook to prepare the dataset, fine-tune YOLOv8, evaluate the model, and visualize predictions.

## 🔍 Potential Applications

A pothole detection system can be integrated into:

* Road inspection systems
* Smart city applications
* Vehicle-mounted camera systems
* Road maintenance workflows
* Intelligent transportation systems
* Automated infrastructure monitoring

## 🔮 Future Improvements

Possible extensions include:

* Training with a larger and more diverse dataset.
* Hyperparameter optimization.
* Data augmentation for different weather and lighting conditions.
* Comparing YOLOv8n with larger YOLOv8 variants.
* Real-time detection using video or webcam input.
* Model optimization using **ONNX** or other inference formats.
* Deployment through **FastAPI** or an edge-device application.
* Pothole severity estimation based on detected size.
* Integrating GPS information for road maintenance mapping.

## 📚 References

* Ultralytics YOLOv8
* PyTorch
* OpenCV

## 👨‍💻 Author

**Abdelrahman Ramadan**

AI / Machine Learning Engineer
Computer Vision & Deep Learning



