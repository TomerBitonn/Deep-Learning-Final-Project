# Boxing Jab Technique Classification 🥊

**Author:** Tomer Biton

**Course:** Deep Learning Final Project

## Project Overview
This project involves the design and implementation of a custom Convolutional Neural Network (CNN) built with PyTorch. The model acts as an AI coach, classifying skeletal images of boxing stances and jab executions into four categories:
1. Correct Stance
2. Incorrect Stance
3. Correct Execution (Jab)
4. Incorrect Execution (Jab)

## Key Features & Analysis
* **Custom CNN Architecture:** Engineered specifically for spatial feature extraction of biomechanical data (Conv2d, ReLU, MaxPool2d, Dropout).
* **Data Leakage Analysis:** Identified and documented a critical data leakage challenge caused by random frame splitting, proposing a Subject-ID based split for future work.
* **Baseline Comparison:** Proved the effectiveness of the CNN by comparing it against a simple Linear baseline model.
* **Unseen Data Inference:** Includes a live testing script to evaluate the model on completely unseen real-world images.
