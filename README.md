\# Face Mask Detection System 😷



A real-time face mask detection system using CNN (Convolutional Neural Network) built with TensorFlow, Keras and OpenCV.



\## Demo





\## How It Works



\- Webcam captures live video frames

\- Haar Cascade detects faces in each frame

\- CNN model classifies each face as \*\*Mask\*\* or \*\*No Mask\*\*

\- Shows confidence percentage with color-coded box



\## Features



\- Real-time face detection using OpenCV Haar Cascade

\- CNN model trained from scratch on custom dataset

\- Green box for Mask, Red box for No Mask

\- Confidence percentage display

\- Works on live webcam feed



\## CNN Architecture



```

Input (64x64x3)

&#x20;   ↓

Conv2D (32 filters) + ReLU

&#x20;   ↓

MaxPooling2D (2x2)

&#x20;   ↓

Conv2D (64 filters) + ReLU

&#x20;   ↓

MaxPooling2D (2x2)

&#x20;   ↓

Flatten

&#x20;   ↓

Dense (128) + ReLU

&#x20;   ↓

Dropout (0.5)

&#x20;   ↓

Dense (2) + Softmax → \[Mask, No Mask]

```



\## Dataset



```

dataset/

├── with\_mask/       ← 50 selfie images with mask

└── without\_mask/    ← 50 selfie images without mask

```



> Dataset not included. Collect your own using the capture notebook.



\## Tech Stack



\- Python

\- TensorFlow / Keras

\- OpenCV

\- NumPy

\- scikit-learn

\- Jupyter Notebook



\## Project Structure



```

mask\_detection/

├── dataset/

│   ├── with\_mask/

│   └── without\_mask/

├── mask\_detector.keras    ← Trained model

├── training\_curves.png    ← Accuracy \& loss graph

├── Untitled.ipynb         ← Full code (capture + train + detect)

└── README.md

```



\## Setup Instructions



1\. Install dependencies:



```

pip install tensorflow opencv-python scikit-learn numpy

```



2\. Collect dataset by running the capture cell in the notebook



3\. Train the model by running the training cell



4\. Run real-time detection cell



\## Model Performance



\- Training Accuracy: \~95%+

\- Validation Accuracy: \~90%+

\- Early stopping used to prevent overfitting



\## Developer



Rabia Irshad  

GitHub: https://github.com/rabia-irshad2  

LinkedIn: https://www.linkedin.com/in/rabiairshad2

