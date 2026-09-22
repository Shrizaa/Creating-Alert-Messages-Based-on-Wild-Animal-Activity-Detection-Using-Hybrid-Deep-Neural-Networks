# 🐾 WildSense – Wildlife Detection Using Deep Learning

WildSense is a **deep learning-based wildlife detection system** that uses the **YOLOv5 object detection framework** to identify wild animals from visual data.

The project includes a wildlife dataset, image augmentation, a trained detection model, YOLOv5 implementation, test images, and an inference pipeline for detecting animals and displaying their locations using bounding boxes.

## 🎯 Objective

The main objective of WildSense is to automate the detection of wild animals using **computer vision and deep learning**.

The system can serve as a foundation for applications such as:

* Wildlife monitoring
* Forest surveillance
* Wildlife image analysis
* Roadside wildlife detection
* Human–wildlife conflict prevention
* Wildlife alert systems

## ✨ Features

* 🐾 Wildlife object detection
* 🧠 YOLOv5-based deep learning model
* 🖼️ Image-based detection
* 🎥 Support for video and stream sources
* 📦 Bounding-box detection
* 🔍 Configurable confidence and IoU thresholds
* 🧪 Image augmentation for dataset preparation
* 💾 Saving of detection results

## 🔄 Workflow

```text
Wildlife Dataset
       ↓
Image Augmentation
       ↓
Model Training
       ↓
Trained YOLOv5 Model
       ↓
Input Image / Video / Stream
       ↓
YOLOv5 Inference
       ↓
Wildlife Detection
       ↓
Bounding Boxes
       ↓
Detection Output
```

## 🤖 AI Technology

WildSense uses **YOLOv5** for wildlife object detection.

The detection pipeline uses a trained `best.pt` model and performs:

1. Input loading
2. Image preprocessing
3. YOLOv5 inference
4. Non-Maximum Suppression (NMS)
5. Detection processing
6. Bounding-box scaling
7. Detection visualization
8. Output saving

The default detection configuration uses a **0.25 confidence threshold** and **0.45 IoU threshold**.

## 🧪 Image Augmentation

The project includes `Augmentation.py` for increasing the variability of the wildlife dataset.

The augmentation pipeline uses Keras `ImageDataGenerator` with transformations such as:

* Rotation
* Width and height shifting
* Shearing
* Zooming
* Channel shifting
* Horizontal flipping

The augmented images are stored in class-specific directories.

## 📂 Project Structure

```text
WildSense/
├── Animals/          # Wildlife dataset
├── model/            # Trained model
├── testImages/       # Test images
├── yolov5/           # YOLOv5 implementation
├── Augmentation.py   # Image augmentation
├── Main.py           # Wildlife detection pipeline
├── testtrain.py      # Training/testing code
├── requirements.txt  # Project dependencies
└── README.md
```

## 🛠️ Technologies Used

* **Python**
* **YOLOv5**
* **PyTorch**
* **TensorFlow**
* **Keras**
* **OpenCV**
* **NumPy**
* **Pandas**
* **Scikit-learn**
* **Matplotlib**
* **Jupyter Notebook**

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/Shrizaa/WildSense.git
cd WildSense
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## ▶️ Running the Detection

Run the main detection program:

```bash
python Main.py
```

The program loads the trained model and performs detection on the configured input source.

The detection output contains the identified objects with their corresponding bounding boxes and confidence scores.

## 📊 Output

The system produces an annotated image containing bounding boxes around detected wildlife.

Example workflow:

```text
Input Image
     ↓
YOLOv5 Model
     ↓
Animal Detection
     ↓
Bounding Box + Confidence
     ↓
Output Image
```

## 🌿 Applications

WildSense can be used as a foundation for:

* Wildlife monitoring systems
* Forest surveillance
* Roadside animal detection
* Wildlife research
* Camera-based animal monitoring
* Human–wildlife conflict prevention

## 🔮 Future Scope

The current detection system can be extended with:

* Real-time CCTV integration
* GPS-based location tracking
* Automated SMS/mobile alerts
* Voice-based warnings
* Wildlife risk-level classification
* Roadside camera integration
* Cloud-based monitoring
* Multilingual wildlife alerts
* Wildlife movement tracking

## 📌 Project Information

**Project Name:** WildSense
**Domain:** Artificial Intelligence & Computer Vision
**Task:** Wildlife Object Detection
**Framework:** YOLOv5
**Language:** Python
**Model:** YOLOv5 trained model (`best.pt`)

## 👩‍💻 Author

**Shrizaa**

GitHub Repository: https://github.com/Shrizaa/WildSense
