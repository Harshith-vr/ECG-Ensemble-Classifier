# ECG Ensemble Classifier

## Overview

This project focuses on the classification of cardiovascular conditions from ECG images using a hybrid deep learning and machine learning approach.

A Convolutional Neural Network (CNN) is used to extract features from preprocessed ECG images. These extracted features are then provided to multiple machine learning classifiers. The predictions of these classifiers are combined using a weighted ensemble strategy to obtain the final classification.

## Dataset Classes

The ECG images belong to four categories:

- Abnormal Heartbeats (AHB)
- Normal Heartbeats (NHB)
- History of Myocardial Infarction (HMI)
- Myocardial Infarction (MI)

The dataset is not included in this repository.

## Methodology

The overall pipeline is:

ECG Images  
→ Image Preprocessing  
→ CNN Feature Extraction  
→ Feature Scaling  
→ Machine Learning Classifiers  
→ Weighted Ensemble  
→ Final Prediction

### Image Preprocessing

The preprocessing pipeline includes:

- Grayscale conversion
- Cropping
- Median filtering
- Canny edge detection
- Adaptive thresholding
- Image inversion
- Histogram equalization
- Resizing to 300 × 300
- Pixel normalization

### CNN Feature Extraction

A CNN is trained on the ECG images and used as a feature extractor.

The CNN contains convolutional layers with:

- 8 filters
- 16 filters
- 32 filters
- 64 filters
- 128 filters

The final feature layer generates a 25-dimensional feature vector for each ECG image.

### Machine Learning Models

The extracted CNN features are used to train:

- XGBoost
- Decision Tree
- Random Forest
- LightGBM
- CatBoost

### Weighted Ensemble

The probability outputs from all five classifiers are combined using a weighted ensemble.

The program searches for the best weight combination where the weights sum to 1.

The final prediction is based on the weighted combination of:

- XGBoost
- Decision Tree
- Random Forest
- LightGBM
- CatBoost

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification report

## Technologies Used

- Python
- TensorFlow
- Keras
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- OpenCV
- NumPy

## Repository Structure

```text
ECG-Ensemble-Classifier/
│
├── ECG_Ensemble_Classifier_Organized.ipynb
├── README.md
└── .gitignore
