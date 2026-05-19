# Exoplanet Detection Machine Learning

## Overview
A machine learning project for detecting exoplanets from light-curve data, plus a Gradio light-curve viewer prototype.

## Problem Statement
Astronomical light curves can be noisy and imbalanced, requiring preprocessing and classification workflows for candidate exoplanet detection.

## Features
- Light-curve data preprocessing
- Classical ML and CNN model experiments
- Confusion matrix and classification report evaluation
- Gradio viewer prototype

## Tech Stack
- Python
- Pandas
- Scikit-learn
- TensorFlow
- Keras
- LightGBM
- Gradio

## Dataset
- exoTrain.csv
- exoTest.csv

## Models / Algorithms
- Logistic Regression
- KNN
- CNN
- LightGBM

## Results
The notebooks include confusion matrix and classification report evaluation code. No final metric summary was extracted as a single verified result.

## Project Structure
- notebooks/
  - exoplanet-detection-ml.ipynb
  - exoplanet-light-curve-viewer.ipynb

## How to Run
- `pip install -r requirements.txt`
- `jupyter notebook notebooks/exoplanet-detection-ml.ipynb`

## Screenshots / Demo
Screenshots or demo media can be added after deployment.

## Future Improvements
- Add dataset source instructions
- Handle class imbalance explicitly
- Deploy the light-curve viewer

## Author
Ramadan Mohamed Hassan
