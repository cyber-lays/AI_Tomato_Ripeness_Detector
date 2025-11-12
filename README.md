# AI Tomato Ripeness Detector

This project uses **Deep Learning** and **Computer Vision** techniques to automatically detect the ripeness stage of tomatoes — whether they are **unripe**, **ripe**, or **rejected**.

---

## Project Overview

The goal of this project is to build a **Convolutional Neural Network (CNN)** model capable of classifying tomato images based on their ripeness level.

The system can assist in **automated fruit grading** in agriculture and food industries, reducing human effort and improving accuracy.

---

## Technologies Used

- **Python 3**
- **NumPy** – Numerical computations  
- **Matplotlib** – Data visualization  
- **OpenCV (cv2)** – Image preprocessing  
- **Scikit-learn** – Data splitting and preprocessing  
- **TensorFlow / Keras** – Deep Learning model (CNN)

---

## Model Architecture

The CNN model includes:
- Convolutional layers (`Conv2D`)
- Pooling layers (`MaxPooling2D`)
- Fully connected layers (`Dense`)
- Dropout for regularization
- Softmax activation for classification

The model is trained using the **Adam optimizer** and **categorical cross-entropy loss**.

---

## Dataset

The dataset consists of tomato images categorized into:
- **Unripe (Green)**
- **Ripe (Red)**
- **Rejected (Damaged)**

Images are resized and preprocessed using OpenCV before training.

---

## ⚙️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/AI_Tomato_Ripeness_Detector.git
   cd AI_Tomato_Ripeness_Detector
