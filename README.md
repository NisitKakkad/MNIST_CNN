# MNIST Handwritten Digit Classification using CNN

A Deep Learning project implementing a **Convolutional Neural Network (CNN)** using PyTorch to classify handwritten digits (0–9) from the MNIST dataset.

This project explores image preprocessing, convolutional layers, max pooling, forward propagation, backpropagation, and model optimization for image classification.

## Overview

The MNIST dataset contains 70,000 grayscale handwritten digit images, each with a resolution of 28 × 28 pixels.

This project uses a CNN to automatically extract visual features from handwritten images and classify them into one of ten digit categories (0–9).

## Model Architecture

The CNN consists of the following layers:

| Layer | Configuration |
|---|---|
| Input | 28 × 28 × 1 |
| Convolutional Layer 1 | 1 → 8 filters, 3 × 3 kernel |
| Activation | ReLU |
| Max Pooling | 2 × 2 |
| Convolutional Layer 2 | 8 → 16 filters, 3 × 3 kernel |
| Activation | ReLU |
| Max Pooling | 2 × 2 |
| Flatten | 784 features |
| Fully Connected Layer 1 | 784 → 64 |
| Activation | ReLU |
| Output Layer | 64 → 10 |

## Technologies Used

- Python
- PyTorch
- TorchVision
- MNIST Dataset

## Training Configuration

| Parameter | Value |
|---|---|
| Dataset | MNIST |
| Training Images | 60,000 |
| Testing Images | 10,000 |
| Batch Size | 64 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | Cross Entropy Loss |
| Epochs | 3 |

## Project Structure

```text
MNIST-CNN-PyTorch/
│
├── main.py
├── README.md
└── .gitignore
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/NisitKakkad/MNIST-CNN-PyTorch.git
```

**2. Navigate to the project directory**

```bash
cd MNIST-CNN-PyTorch
```

**3. Install dependencies**

```bash
pip install torch torchvision
```

**4. Run the project**

```bash
python main.py
```

The MNIST dataset will be downloaded automatically if it is not already available locally.

## Training Process

The model follows the standard deep learning training workflow:

1. Load and preprocess the MNIST dataset.
2. Divide the dataset into batches using DataLoader.
3. Perform forward propagation through the CNN.
4. Calculate classification loss using CrossEntropyLoss.
5. Perform backpropagation using `loss.backward()`.
6. Update model parameters using the Adam optimizer.
7. Evaluate the trained model on the test dataset.

## Model Evaluation

The trained CNN is evaluated using classification accuracy on the MNIST test dataset.

Accuracy is calculated as:

```python
accuracy = (correct / total) * 100
```

The final test accuracy is displayed after the evaluation process.

## Learning Outcomes

Through this project, I explored:

- Building CNN architectures using PyTorch.
- Understanding convolution and pooling operations.
- Extracting image features using convolutional layers.
- Implementing forward and backward propagation.
- Training neural networks using Adam optimization.
- Evaluating image classification models.
- Working with image datasets using TorchVision.

## Future Improvements

- Experiment with additional convolutional layers.
- Implement Dropout and Batch Normalization.
- Apply data augmentation.
- Visualize convolutional feature maps.
- Experiment with different optimizers and learning rates.
- Improve classification accuracy through hyperparameter tuning.

## Author

**Nisit Kakkad**

- GitHub: [@NisitKakkad](https://github.com/NisitKakkad)
- LinkedIn: [Connect with me](https://www.linkedin.com/)

---

*Built as part of my journey into Deep Learning and Computer Vision using PyTorch.*
