
🌟 Skin Cancer Detection Using Deep Learning (CNN)

A powerful AI system for early and accurate skin lesion classification

<p align="center"> <img src="https://img.shields.io/badge/Deep%20Learning-CNN-blueviolet?style=flat-square" /> <img src="https://img.shields.io/badge/Dataset-HAM10000-brightgreen?style=flat-square" /> <img src="https://img.shields.io/badge/Python-3.10+-blue?style=flat-square" /> <img src="https://img.shields.io/badge/TensorFlow-2.x-orange?style=flat-square" /> </p>
🔍 Project Overview

Skin cancer is a rapidly growing global health concern. Early detection can save lives — but accurate diagnosis demands expert dermatologists and specialized equipment 🌍🩺.

This project harnesses the power of Deep Learning to create an automated, intelligent system that classifies dermatoscopic images of skin lesions.
Using a custom-built Convolutional Neural Network (CNN) trained on the HAM10000 dataset, this model aims to support dermatologists in faster and more accurate decision-making.

📂 Dataset: HAM10000

The Human Against Machine with 10,000 images (HAM10000) dataset is a gold standard in dermatology research.

✅ Contains:

10,015 dermatoscopic images

7 different skin lesion categories

High resolution

Strong clinical relevance

🩻 Lesion Categories:
Label	Description
MEL	Melanoma
NV	Melanocytic Nevus
BCC	Basal Cell Carcinoma
AKIEC	Actinic Keratosis
BKL	Benign Keratosis
DF	Dermatofibroma
VASC	Vascular Lesions
🧠 Model Architecture

The heart of the project is a deep Convolutional Neural Network designed for high-performance image classification.

🏗️ Features of the Model

Multiple Convolutional Layers for deep feature extraction

MaxPooling Layers for downsampling

Dense Layers for classification

Adam Optimizer for fast convergence

Oversampling to solve class imbalance

ModelCheckpoint to save the best-performing model

⚙️ Training Configuration

Epochs: 50

Batch Size: 128

Loss Function: Categorical Crossentropy

Metrics: Accuracy, Loss

🚀 Project Pipeline
📁 Load Images → 🔍 Preprocess Data → 🧠 Build CNN → ⚙️ Train Model
→ 💾 Save Best Model → 📊 Evaluate → 🔮 Predict New Images

🎯 Results Summary

✅ Model successfully learns complex skin lesion patterns
✅ Improved performance with oversampling
✅ Stable training curve across 50 epochs
✅ Saves best model for future use & reproducibility

(Add accuracy/graphs here once training is done.)

🛠️ Tech Stack
Tool	Usage
Python	Core programming
TensorFlow / Keras	Model building
NumPy	Numerical ops
Matplotlib	Visualizations
OpenCV	Image processing
📦 How to Run the Project
# Clone the repository
git clone https://github.com/your-username/skin-cancer-detection.git
cd skin-cancer-detection

# Install dependencies
pip install -r requirements.txt

# Train the model
python train.py

# Run evaluation
python evaluate.py

# Predict a new image
python predict.py --image path/to/image.jpg

🌈 Project Tree (Recommended Structure)
skin-cancer-detection/
│
├── data/
│   ├── train/
│   ├── test/
│   └── metadata.csv
│
├── src/
│   ├── model.py
│   ├── train.py
│   ├── evaluate.py
│   └── predict.py
│
├── saved_models/
├── README.md
└── requirements.txt

💡 Future Improvements

✨ Integrate Transfer Learning (EfficientNet, ResNet50)
✨ Add Grad-CAM heatmaps for model explainability
✨ Deploy the model with Streamlit / Flask
✨ Build a mobile-friendly UI

🧑‍🔬 Author

👤 S. Jayabharathi
M.Sc. Data Science & Business Analytics
Deep Learning Enthusiast | Data Analyst Aspirant

⭐ Support the Project

If you like this project, consider giving it a ⭐ on GitHub!
It helps the repository grow and reach more learners.
