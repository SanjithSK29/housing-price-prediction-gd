# Housing Price Prediction using Gradient Descent

A machine learning project that implements linear regression from scratch using gradient descent to predict housing prices based on house features.

## Project Overview

This project demonstrates the implementation of a linear regression model without using external machine learning libraries. The model predicts house prices using features like living area and number of bedrooms from the Ames Housing dataset.

## Features

- **Linear Regression from Scratch**: Custom implementation of gradient descent algorithm
- **Data Normalization**: Feature scaling for improved model performance
- **Comprehensive Analysis**: MSE calculation on both normalized and original scales
- **Visualization**: Loss curve plotting to monitor training progress
- **Error Metrics**: Multiple evaluation metrics including MSE, RMSE, and percentage error

## Dataset

The project uses the Ames Housing dataset which includes:
- **train.csv**: Training data with house features and sale prices
- **test.csv**: Test data for predictions
- **data_description.txt**: Detailed description of all features
- **sample_submission.csv**: Format for competition submissions

### Key Features Used
- `GrLivArea`: Above ground living area in square feet
- `BedroomAbvGr`: Number of bedrooms above ground level
- `SalePrice`: Target variable (house sale price)

## Implementation Details

### Model Architecture
- **Algorithm**: Linear Regression with Gradient Descent
- **Features**: 2 input features (living area, bedrooms)
- **Optimization**: Custom gradient descent implementation
- **Normalization**: Z-score standardization for features

### Key Components
1. **Data Preprocessing**: Feature selection and normalization
2. **Model Training**: Gradient descent optimization
3. **Loss Calculation**: Mean Squared Error (MSE)
4. **Evaluation**: Multiple metrics on different scales
5. **Visualization**: Training loss curves

## Code Structure

```
housing_pred.ipynb          # Main Jupyter notebook
├── Data Loading           # Import and explore dataset
├── Data Preprocessing     # Feature selection and normalization
├── Model Implementation   # Gradient descent algorithm
├── Training Loop         # Model optimization
├── Evaluation           # Performance metrics
└── Visualization        # Loss curves and analysis
```

## Key Results

The model demonstrates:
- Successful convergence during training
- Decreasing loss over epochs
- Realistic price predictions on test samples
- Proper handling of normalized vs. original scale metrics

## Mathematical Foundation

### Linear Regression
```
y = w1 * x1 + w2 * x2 + b
```

### Gradient Descent Updates
```
w = w - α * (1/m) * X^T * (y_pred - y_actual)
b = b - α * (1/m) * Σ(y_pred - y_actual)
```

### Loss Function
```
MSE = (1/2m) * Σ(y_pred - y_actual)²
```

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- Jupyter Notebook

## Usage

1. Clone the repository
2. Open `housing_pred.ipynb` in Jupyter Notebook
3. Run all cells sequentially
4. Observe training progress and results

## Model Performance

The implementation includes analysis of:
- Training loss convergence
- MSE on normalized scale vs. original price scale
- RMSE as percentage of mean house price
- Prediction accuracy on sample data

## Learning Outcomes

This project demonstrates:
- Implementation of gradient descent from scratch
- Understanding of data normalization effects
- Proper evaluation metrics for regression problems
- Visualization of model training progress
- Mathematical foundations of linear regression

## Future Improvements

Potential enhancements include:
- Adding more features for better predictions
- Implementing regularization techniques
- Comparing with sklearn implementations
- Cross-validation for model evaluation
- Feature engineering and selection

## Author

Sanjith SK

## License

This project is open source and available under the MIT License. 