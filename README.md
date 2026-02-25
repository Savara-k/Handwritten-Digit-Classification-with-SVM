# Handwritten-Digit-Classification-with-SVM

Support Vector Machines, Kernel Experiments, Scaling, and Cross-Validation
## Overview
This project classifies handwritten digits (0–9) from the MNIST dataset using Support Vector Machines (SVM) from scikit-learn. MNIST consists of 28×28 grayscale images, and each image is converted into a flattened feature vector for traditional machine learning.
The focus of this project is not just getting high accuracy, but understanding SVM behavior through:
* Hard vs soft margins (tuning C)
* Kernel “tricks” (linear, RBF, polynomial, etc.)
* Feature scaling comparisons
* Cross-validation evaluation
* Confusion matrix analysis

---
## Objectives
- Load MNIST dataset from tensorflow.keras.datasets
- Split into training and test sets
- Flatten images into vectors and normalize values
- Reduce dataset size to 10,000 samples
- Train SVM models using:
- Hard vs soft margin comparison (C tuning)
- Kernel experiments (linear / rbf / poly / sigmoid)
- Apply cross-validation
- Use feature scaling when necessary:
- StandardScaler, MinMaxScaler, RobustScaler
- Evaluate best model with:
- Accuracy score
- Confusion matrix visualization

---
## Dataset
MNIST Handwritten Digits
70,000 total images (28×28 grayscale)
Digits: 0 through 9
Pixel values: 0–255 (normalized to 0–1)
For this project, the dataset was reduced to: 10,000 samples total 

---
## Methodology
### 1) Data Preparation
- Split into training and test sets
- Flatten images from 28×28 → 784-length vectors
- Normalize pixel values using NumPy:
- X = X / 255.0
- Subsample dataset down to 10,000
  
### 2) Baseline SVM Model
- Trained an initial SVM classifier and recorded baseline performance before tuning.
  
### 3) Hard vs Soft Margin Experiments
- Compared different C values:
- Lower C → softer margin, more tolerance for misclassification
- Higher C → harder margin, less tolerance, risk of overfitting
  
### 4) Kernel Experiments (Kernel Trick)
  Tested multiple kernels to find the best fit for MNIST:
- linear
- rbf
- poly
- sigmoid
This step helps compare whether MNIST is best separated linearly or benefits from non-linear separation.

### 5) Feature Scaling Tests
Because SVM performance can be sensitive to feature magnitude, multiple scalers were tested:
- StandardScaler
- MinMaxScaler
- RobustScaler
- Scaling was evaluated as part of model selection.

### 6) Cross-Validation
Used cross-validation (e.g., k-fold CV) to measure generalization performance and reduce reliance on a single train/test split.
Cross-validation results were compared against test accuracy to explain:
- generalizability
- variance between folds
- overfitting risks

---
## Evaluation
Final evaluation included:
* Best model accuracy score
* Confusion matrix visualization
* Classification breakdown by digit class
* Comparison between test accuracy and cross-validation accuracy

---
## Key Concepts Demonstrated
* SVM margins: hard vs soft (C tuning)
* Kernel trick: enabling non-linear decision boundaries
* Scaling importance: SVM sensitivity to feature ranges
* Cross-validation: more reliable model evaluation than one split
* Confusion matrix: identifying misclassified digit pairs (ex: 4 vs 9)

---
## Tech Stack
* Python
* NumPy — normalization and reshaping
* TensorFlow/Keras — MNIST dataset loading
* Scikit-learn — SVM, scalers, cross-validation, metrics
* Matplotlib/Seaborn — confusion matrix visualization
