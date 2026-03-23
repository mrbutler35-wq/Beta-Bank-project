# Beta Bank Customer Churn Prediction

## Overview
This project predicts customer churn for Beta Bank using machine learning techniques. The dataset contains information about 10,000 customers, and the goal is to identify customers likely to leave the bank.

The project demonstrates standard ML phases: data preparation, exploratory data analysis, handling class imbalance, model training, and evaluation.

## Dataset
- **File**: `Churn.csv`
- **Size**: 10,000 customers
- **Features**: Customer demographics, account information, and banking behavior
- **Target**: `Exited` (1 if customer churned, 0 otherwise)
- **Class Distribution**: Imbalanced (80% stayed, 20% churned)

## Installation
1. Ensure you have Python 3.7+ installed.
2. Install required packages:
   ```bash
   pip install pandas scikit-learn matplotlib
   ```
   Or if using conda:
   ```bash
   conda install pandas scikit-learn matplotlib
   ```

## Usage
1. Open the Jupyter notebook `Beta Bank.ipynb`.
2. Run all cells in order to execute the complete analysis.
3. The notebook includes:
   - Data loading and preprocessing
   - Feature engineering
   - Model training with imbalance handling
   - Evaluation and visualizations

## Model Details
- **Algorithm**: Random Forest Classifier
- **Imbalance Handling**: Upsampling of minority class
- **Evaluation Metrics**: F1-score, AUC-ROC
- **Final Performance**:
  - F1 Score: 0.61
  - AUC-ROC: 0.86

## Visualizations
The notebook includes:
- Class distribution bar chart
- ROC curve
- Precision-Recall curve

## Project Structure
```
Beta Bank/
├── Beta Bank.ipynb          # Main analysis notebook
├── Churn.csv               # Dataset
└── README.md               # This file
```

## Author
Larry Butler

## Date
March 22, 2026

## License
This project is for educational purposes. Please cite if used in research.