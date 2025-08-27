# Credit Card Fraud Detection Project

## Overview
This project implements a machine learning solution for detecting fraudulent credit card transactions. The system uses various classification algorithms to identify potentially fraudulent activities with high accuracy.

## Dataset
The dataset used is the popular "creditcard.csv" file, which contains transactions made by credit cards in September 2013 by European cardholders. It contains 31 variables:
- Time: Seconds elapsed between each transaction and the first transaction
- V1-V28: Principal components obtained with PCA (anonymized features)
- Amount: Transaction amount
- Class: Target variable (1 for fraud, 0 for legitimate)

## Project Structure
### 1. Data Exploration and Preprocessing
- Loaded and examined the dataset structure
- Identified class imbalance (only 0.17% fraud cases)
- Handled missing values and duplicates
- Generated visualizations to understand data distribution

### 2. Handling Class Imbalance
- Applied SMOTE (Synthetic Minority Over-sampling Technique) to balance the dataset
- Created equal representation of fraud and legitimate transactions
- Resulted in a balanced dataset of 283,726 transactions for each class

### 3. Model Implementation
Trained and evaluated three different classification algorithms:

#### Decision Tree Classifier
- Used entropy as criterion with max depth of 4
- Achieved strong performance metrics

#### K-Nearest Neighbors (KNN)
- Implemented with 7 neighbors
- Demonstrated good classification capabilities

#### Random Forest Classifier
- Ensemble method with multiple decision trees
- Delivered the best performance among all models

### 4. Performance Evaluation
Each model was evaluated using:
- Accuracy score
- Precision score
- Recall score
- F1-score
- Confusion matrix visualization

## Key Findings

1. **Data Characteristics**:
   - Extreme class imbalance in original data (492 fraud cases vs 284,315 legitimate)
   - No missing values in the dataset
   - Some duplicate records were identified and removed

2. **Model Performance**:
   - Random Forest achieved the highest accuracy (99.9%)
   - All models showed strong performance after addressing class imbalance
   - The balanced dataset significantly improved model training

3. **Visual Insights**:
   - Correlation heatmaps showed relationships between features
   - Scatter plots revealed patterns in transaction timing and amounts
   - Confusion matrices provided clear visualization of classification results

## Technical Requirements

### Libraries Used
- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- imbalanced-learn (for SMOTE)

### Installation
```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn
```
## How to Run
1. Ensure all required libraries are installed
2. Place the "creditcard.csv" file in the appropriate directory
3. Run the code cells sequentially
4. The models will train and output performance metrics

## Results
The Random Forest classifier demonstrated exceptional performance:
- Accuracy: 99.9%
- Precision: 99.9%
- Recall: 99.9%
- F1-Score: 99.9%

This indicates the model is highly effective at distinguishing between legitimate and fraudulent transactions while minimizing false positives and false negatives.

## Future Improvements
- Experiment with additional algorithms (XGBoost, Neural Networks)
- Implement feature engineering to enhance model performance
- Develop a real-time fraud detection system
- Create an API for integration with payment processing systems

## Acknowledgments
The dataset was sourced from Kaggle's Credit Card Fraud Detection competition, containing real-world transaction data provided by a major European cardholder company.