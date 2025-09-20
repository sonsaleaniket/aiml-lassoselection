# LASSO Selection Project

A Python implementation demonstrating LASSO (Least Absolute Shrinkage and Selection Operator) regression for feature selection and regularization.

## Overview

This project showcases how LASSO regression can be used to:
- Perform feature selection by shrinking less important coefficients to zero
- Regularize linear regression to prevent overfitting
- Compare different regularization strengths (alpha values)

## Features

- **Sample Dataset**: Uses a simple educational dataset with study hours, previous exam scores, and pass/fail outcomes
- **Train-Test Split**: Implements proper data splitting for model evaluation
- **Multiple Alpha Values**: Tests different regularization parameters to show their impact
- **Performance Metrics**: Uses R-squared score to evaluate model performance
- **Coefficient Analysis**: Displays how LASSO affects feature coefficients

## Dataset

The project uses a synthetic dataset with:
- **StudyHours**: Number of hours studied (1-10)
- **PrevExamScore**: Previous exam score (30-85)
- **Pass**: Binary outcome (0 = Fail, 1 = Pass)

## Installation

1. Clone or download this repository
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Dependencies

- `pandas`: Data manipulation and analysis
- `scikit-learn`: Machine learning library for LASSO regression
- `statsmodels`: Statistical modeling (optional, for advanced analysis)

## Usage

Run the main script:

```bash
python lasso_selection.py
```

## Output

The script will display:
- R-squared score for the initial model
- LASSO coefficients showing feature importance
- Comparison of different alpha values with their respective:
  - R-squared scores
  - Feature coefficients

## Understanding LASSO

LASSO regression adds a penalty term to the ordinary least squares objective function:

**Cost Function**: `RSS + α × Σ|βᵢ|`

Where:
- `RSS` = Residual Sum of Squares
- `α` = Regularization parameter (alpha)
- `βᵢ` = Feature coefficients

**Key Benefits**:
- **Feature Selection**: Automatically sets less important coefficients to zero
- **Overfitting Prevention**: Reduces model complexity
- **Interpretability**: Creates sparse models with fewer features

## Alpha Parameter

The `alpha` parameter controls regularization strength:
- **Low alpha (0.01-0.1)**: Less regularization, more features retained
- **High alpha (0.5-1.0)**: More regularization, fewer features retained
- **Very high alpha**: May over-regularize and remove important features

## Example Output

```
R-squared score: 0.75
LASSO Coefficients: [0.05, 0.02]
Alpha: 0.01, R-squared score: 0.78, Coefficients: [0.08, 0.03]
Alpha: 0.05, R-squared score: 0.76, Coefficients: [0.06, 0.02]
Alpha: 0.1, R-squared score: 0.75, Coefficients: [0.05, 0.02]
Alpha: 0.5, R-squared score: 0.70, Coefficients: [0.02, 0.01]
Alpha: 1.0, R-squared score: 0.65, Coefficients: [0.01, 0.00]
```

## Learning Objectives

This project helps understand:
1. How LASSO regression works
2. The impact of regularization on model performance
3. Feature selection through coefficient shrinkage
4. Choosing appropriate alpha values
5. Evaluating model performance with R-squared

## Extensions

Consider exploring:
- Cross-validation for optimal alpha selection
- Different datasets with more features
- Comparison with Ridge regression
- Visualization of coefficient paths
- Real-world applications

## License

This project is for educational purposes and learning machine learning concepts.
