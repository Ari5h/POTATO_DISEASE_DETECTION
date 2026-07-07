# Potato Disease Detection using TensorFlow

## Overview

This project is a deep learning-based potato disease detection system built using TensorFlow. The model classifies potato leaf images into three categories:

- Healthy
- Early Blight
- Late Blight

The objective of this project is to provide an accurate and efficient solution for identifying common potato diseases from leaf images using deep learning.

---

## Features

- Classifies potato leaf images into three categories:
  - Healthy
  - Early Blight
  - Late Blight
- Built using TensorFlow and Keras
- Uses the TensorFlow `tf.data` input pipeline for efficient data loading and preprocessing
- Achieved **99.6% test accuracy**
- End-to-end image classification pipeline

---

## Dataset

The model was trained on a potato leaf image dataset consisting of three classes:

- Healthy
- Early Blight
- Late Blight

DATASET - https://www.kaggle.com/datasets/emmarex/plantdisease

---

## Model Performance

| Metric | Value |
|--------|-------|
| Test Accuracy | **99.6%** |

---

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Jupyter Notebook

---



## Future Improvements

The project can be enhanced further by:

- Developing a modern frontend using React.js.
- Deploying the model using TensorFlow Serving for scalable inference.
- Building a FastAPI backend for serving prediction APIs.
- Containerizing the application using Docker.
- Deploying the complete application on cloud platforms such as AWS, Google Cloud, or Azure.
- Extending the model to detect additional potato diseases and diseases affecting other crops.
- Optimizing the model for faster inference and deployment on edge devices.
- Developing a mobile application for real-time disease detection.
