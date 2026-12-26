# Smart Crop Recommendation Using ANN

## Overview
Smart Crop Recommendation is a machine learning project that predicts the most suitable crop based on soil nutrients and environmental conditions.

The project explores multiple machine learning algorithms and Artificial Neural Networks to compare their classification performance.

## Dataset
- Source: Kaggle Crop Recommendation Dataset
- Total records: 2,200
- Features: 7
- Target classes: 22 crops
- Problem type: Supervised Multiclass Classification

### Input Features
- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- pH
- Rainfall

## Models Implemented
1. Artificial Neural Network (TensorFlow/Keras)
2. Decision Tree
3. Random Forest
4. K-Nearest Neighbors (KNN)
5. Gaussian Naive Bayes

Two ANN configurations were also tested using different learning rates.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## Model Comparison

| Model | Accuracy |
|---|---:|
| Random Forest | 99.77% |
| Gaussian Naive Bayes | 99.32% |
| ANN | 98.86% |
| Decision Tree | 98.18% |
| KNN (Distance) | 97.50% |

*Results are from the current experimental evaluation. Ensure all models are evaluated on the same test set.*

## Key Learning Outcomes
- Data preprocessing and feature scaling
- Label encoding and train-test splitting
- Building and training neural networks
- Implementing classical machine learning algorithms
- Model evaluation using accuracy, precision, recall and F1-score
- Comparing machine learning models

## How to Run
1. Clone this repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Open the Jupyter Notebook.
4. Run the notebook cells.

## Author
BS Computer Science Student Hamza Abdul Qadeer | AI & Machine Learning Enthusiast