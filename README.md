# Part 1: Neural Network Fundamentals and Training Behavior Analysis

## Overview

This project demonstrates the implementation and analysis of a feed-forward neural network for a supervised learning problem using a customer churn dataset. The main objective is to understand how neural networks learn through forward propagation, loss calculation, backpropagation, and parameter updates.

The project covers dataset exploration, preprocessing, neural network model building, training behavior analysis, evaluation metrics, and hyperparameter experimentation.

---

# Dataset

Dataset used: Customer Churn Dataset

The dataset contains customer-related information such as:

- Region
- Plan type
- Contract type
- Payment method
- Tenure
- Monthly charges
- Login frequency
- Support tickets
- Satisfaction score
- Data usage
- Referral count
- Churn status

### Target Variable

- `0` → Retained Customer
- `1` → Churned Customer

### Dataset Size

- Rows: 2000
- Columns: 17

---

# Project Structure

```text
part-1-neural-network-analysis/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── results/
    ├── model_comparison_table.csv
    ├── model_comparison_table.png
    └── evaluation_outputs.png
```

---

# Technologies Used

- Python
- Jupyter Notebook / Google Colab
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# Task 1: Dataset Understanding

The dataset was loaded using Pandas and basic exploratory analysis was performed.

## Steps Performed

- Loaded CSV dataset
- Checked dataset dimensions
- Identified numerical and categorical features
- Verified missing values
- Generated statistical summary
- Visualized target variable distribution

## Observations

- No missing values were present in the dataset.
- The dataset contains both numerical and categorical features.
- The target variable is highly imbalanced:
  - Most customers were retained.
  - Very few customers churned.

This imbalance affected churn prediction performance later during evaluation.

---

# Task 2: Data Preprocessing

The dataset was prepared for neural network training.

## Preprocessing Steps

### 1. Dropping Identifier Column

The `customer_id` column was removed because it does not contribute to prediction.

### 2. Encoding Categorical Features

Categorical columns were converted into numerical format using `LabelEncoder`.

Encoded columns:
- region
- plan_type
- contract_type
- payment_method

### 3. Feature Scaling

Numerical features were standardized using `StandardScaler`.

This helps neural networks train more efficiently because all features are placed on a similar scale.

### 4. Train-Test Split

Dataset split:
- Training set: 80%
- Testing set: 20%

---

# Task 3: Neural Network Model Building

A feed-forward neural network was implemented using TensorFlow/Keras.

## Model Architecture

### Input Layer
- Accepts 15 processed input features.

### Hidden Layers
- Dense hidden layers with ReLU activation.

### Output Layer
- Single neuron with Sigmoid activation for binary classification.

## Loss Function

- Binary Crossentropy

## Optimizer

- Adam Optimizer

---

# Task 4: Training and Evaluation

The neural network was trained for 30 epochs with validation splitting.

## Evaluation Metrics

- Training Accuracy
- Testing Accuracy
- Training Loss
- Testing Loss
- Classification Report
- Confusion Matrix

## Model Performance

| Metric | Value |
|---|---|
| Training Accuracy | 98.50% |
| Testing Accuracy | 98.25% |
| Training Loss | 0.0521 |
| Testing Loss | 0.0899 |

---

# Evaluation Outputs

The following visualizations were generated:

- Accuracy vs Epoch graph
- Loss vs Epoch graph
- Confusion Matrix

These outputs are stored in:

```text
results/evaluation_outputs.png
```
![Evaluation Outputs](results/evaluation_outputs.png)

---

# Interpretation of Results

The model achieved high overall accuracy on both training and testing datasets, indicating that the neural network learned useful patterns from the customer data.

The training loss continuously decreased while validation loss remained relatively stable, suggesting only mild overfitting.

However, the confusion matrix revealed an important limitation:

- The model correctly classified retained customers.
- The model failed to correctly identify churned customers.

This occurred because the dataset is highly imbalanced, with significantly fewer churn cases compared to retained customers.

Therefore, despite high accuracy, the model was not effective at detecting the minority churn class.

---

# Task 5: Hyperparameter Experimentation

Multiple experiments were performed by modifying:

- Number of hidden layers
- Number of neurons
- Learning rate
- Activation function
- Batch size

## Experimental Configurations

1. Baseline Model
2. Deeper Network
3. High Learning Rate
4. Low Learning Rate
5. Tanh Activation
6. Large Batch Size

## Hyperparameter Comparison Results

| Configuration | Test Accuracy |
|---|---|
| Baseline | 98.25% |
| Deeper Network | 97.50% |
| High Learning Rate | 98.00% |
| Low Learning Rate | 98.25% |
| Tanh Activation | 98.50% |
| Large Batch Size | 98.25% |

The best-performing configuration used:
- Tanh activation
- Learning rate = 0.001

Comparison outputs are stored in:

```text
results/model_comparison_table.csv
results/model_comparison_table.png
```
![Model Comparison](results/model_comparison_table.png)

---

# Task 6: Final Reflection

## Role of Weights and Biases

Weights determine the importance of input features, while biases help shift activation outputs for better fitting. These parameters are updated during backpropagation to minimize prediction error.

## Importance of Activation Functions

Activation functions introduce non-linearity into neural networks. Without them, the network would behave like a simple linear model and fail to learn complex relationships.

## Effect of Learning Rate

- Very high learning rate:
  - Causes unstable learning and overshooting.

- Very low learning rate:
  - Makes training extremely slow.

Proper learning rate selection is important for stable convergence.

## Underfitting vs Overfitting

The baseline model showed mild overfitting because training accuracy was slightly higher than testing accuracy.

The deeper neural network showed clearer overfitting:
- Very high training accuracy
- Lower testing accuracy
- Higher testing loss

This indicates that the deeper model memorized training data instead of generalizing effectively.

---

# Conclusion

This project successfully demonstrated the complete neural network workflow:

- Dataset exploration
- Data preprocessing
- Neural network construction
- Model training
- Evaluation and interpretation
- Hyperparameter experimentation

The experiments showed how neural network performance changes with different configurations and highlighted the importance of handling imbalanced datasets in classification problems.

---

# Installation

Install dependencies using:

```bash
pip install -r requirements.txt
```

