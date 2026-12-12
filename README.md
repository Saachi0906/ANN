# Artificial Neural Networks (ANN)

Artificial neural network projects reconstructed from my NIT Goa internship and additional learning exercises.

## 1. Iris Species Classification

Multiclass classification of Iris flowers using two neural network implementations:

- Custom neural network implemented from scratch using NumPy
- TensorFlow/Keras artificial neural network

### Dataset

The standard Iris dataset is loaded directly using scikit-learn.

- 150 samples
- 4 numerical features
- 3 flower species
- 60% training, 20% validation and 20% testing

### Architecture

Input (4) → Hidden Layer (5, ReLU) → Output (3, Softmax)

### Model Comparison

| Model | Test Accuracy | Macro F1 |
|---|---:|---:|
| NumPy ANN From Scratch | 96.67% | 0.9666 |
| TensorFlow/Keras ANN | 90.00% | 0.8997 |

### Confusion Matrices

![Confusion Matrices](results/iris/confusion_matrices.png)

### Training Curves

![Training Curves](results/iris/training_curves.png)

### Notebook

[Iris Classification ANN](notebooks/01_Iris_Classification_ANN.ipynb)

## Installation

```bash
pip install -r requirements.txt
```

No external dataset download is required for the Iris experiment.

## 2. Fashion-MNIST Clothing Classification

A fully connected Artificial Neural Network for classifying
grayscale clothing images into 10 fashion categories.

### Dataset

- Fashion-MNIST, available directly through TensorFlow/Keras
- 48,000 training images
- 12,000 validation images
- 10,000 test images
- 28 × 28 grayscale images
- 10 clothing categories

### Architecture

Input (28 × 28) → Flatten (784) → Dense (128, ReLU) 
→ Dense (64, ReLU) → Output (10, Softmax)

### Model Performance

| Metric | Test Result |
|---|---:|
| Test Accuracy | 87.15% |
| Test Loss | 0.3570 |
| Macro F1 | 0.8719 |

### Training Curves

![Training Curves](results/fashion_mnist/training_curves.png)

### Confusion Matrix

![Confusion Matrix](results/fashion_mnist/confusion_matrix.png)

### Sample Predictions

![Sample Predictions](results/fashion_mnist/sample_predictions.png)

### Notebook

[Fashion-MNIST ANN](notebooks/02_Fashion_MNIST_ANN.ipynb)

No external dataset files or Google Drive access are required.

## 3. Apple Quality Classification

An independent binary classification project comparing
a traditional Logistic Regression baseline with a
TensorFlow/Keras Artificial Neural Network.

### Dataset

[Apple Quality Dataset — Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/apple-quality)

The dataset contains seven numerical features describing
apple characteristics and two quality classes: good and bad.

### Architecture

Input (7) → Dense (32, Tanh) → Dense (16, Tanh)
→ Output (1, Sigmoid)

### Model Comparison

| Model | Test Accuracy | Macro F1 | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression | 75.83% | 0.7578 | 0.8123 |
| Keras ANN | 92.67% | 0.9267 | 0.9767 |

### Training Curves

![Training Curves](results/apple_quality/training_curves.png)

### Confusion Matrices

![Confusion Matrices](results/apple_quality/confusion_matrices.png)

### ROC Curve

![ROC Curve](results/apple_quality/roc_curve.png)

### Notebook

[Apple Quality ANN](notebooks/03_Apple_Quality_ANN.ipynb)

The dataset is downloaded directly using KaggleHub.