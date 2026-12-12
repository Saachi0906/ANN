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