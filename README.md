# Face Mask Detection System 😷
 
A real-time face mask detection system using CNN (Convolutional Neural Network) built with TensorFlow, Keras and OpenCV.
 
## Demo
 
<img width="991" height="792" alt="Screenshot 2026-06-03 013941" src="https://github.com/user-attachments/assets/ee42a0c6-452e-4263-8667-bb406ec320fa" />

 
## How It Works
 
- Webcam captures live video frames
- Haar Cascade detects faces in each frame
- CNN model classifies each face as **Mask** or **No Mask**
- Shows confidence percentage with color-coded box
## Features
 
- Real-time face detection using OpenCV Haar Cascade
- CNN model trained from scratch on custom dataset
- Green box for Mask, Red box for No Mask
- Confidence percentage display
- Works on live webcam feed
## CNN Architecture
 
```
Input (64x64x3)
    ↓
Conv2D (32 filters) + ReLU
    ↓
MaxPooling2D (2x2)
    ↓
Conv2D (64 filters) + ReLU
    ↓
MaxPooling2D (2x2)
    ↓
Flatten
    ↓
Dense (128) + ReLU
    ↓
Dropout (0.5)
    ↓
Dense (2) + Softmax → [Mask, No Mask]
```
 
## Dataset
 
```
dataset/
├── with_mask/       ← 50 selfie images with mask
└── without_mask/    ← 50 selfie images without mask
```
 
> Dataset not included. Collect your own using the capture notebook.
 
## Tech Stack
 
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- scikit-learn
- Jupyter Notebook
## Project Structure
 
```
mask_detection/
├── dataset/
│   ├── with_mask/
│   └── without_mask/
├── mask_detector.keras    ← Trained model
├── training_curves.png    ← Accuracy & loss graph
├── Untitled.ipynb         ← Full code (capture + train + detect)
└── README.md
```
 
## Setup Instructions
 
1. Install dependencies:
```
pip install tensorflow opencv-python scikit-learn numpy
```
 
2. Collect dataset by running the capture cell in the notebook
3. Train the model by running the training cell
4. Run real-time detection cell
## Model Performance
 
- Training Accuracy: ~95%+
- Validation Accuracy: ~90%+
- Early stopping used to prevent overfitting
## Developer
 
Rabia Irshad  
GitHub: https://github.com/rabia-irshad2  
LinkedIn: https://www.linkedin.com/in/rabiairshad2
