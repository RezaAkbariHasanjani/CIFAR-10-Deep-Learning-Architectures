# CIFAR-10-Deep-Learning-Architectures
Implementation and comparison of three deep learning architectures for CIFAR-10 image classification: a custom CNN, a VGG16-based transfer learning model, and a CNN with depthwise separable convolutions using TensorFlow and Keras.



# CIFAR-10 Deep Learning Architectures

A deep learning project exploring and comparing three different neural network architectures for image classification on the **CIFAR-10 dataset**, implemented using TensorFlow and Keras.

The project focuses on understanding how different CNN architectures and convolution techniques can be applied to image classification tasks.

## 📌 Project Overview

This repository contains three independent implementations of CIFAR-10 image classification:

1. **Custom CNN** – A convolutional neural network built from scratch using standard convolutional layers.
2. **VGG16 Transfer Learning** – A model based on the pretrained VGG16 architecture with a custom classification head.
3. **Depthwise Separable CNN** – A CNN that uses depthwise convolution followed by pointwise convolution to extract features.

## 🧠 Implemented Architectures

### 1. Custom CNN

A CNN architecture designed from scratch, consisting of:

- Convolutional layers (Conv2D)
- Batch Normalization
- ReLU activation
- Max Pooling
- Fully Connected layers
- Dropout regularization
- Softmax output layer

### 2. VGG16 Transfer Learning

A transfer learning approach using the pretrained VGG16 model with ImageNet weights.

Main components:

- Pretrained VGG16 feature extractor
- Global Average Pooling
- Dense layer with 128 neurons
- L2 regularization
- Dropout
- Softmax classification layer

### 3. Depthwise Separable CNN

A CNN architecture that incorporates depthwise separable convolution to explore a more efficient feature extraction approach.

Main components:

- Standard convolutional layers
- Batch Normalization
- ReLU activation
- Max Pooling
- DepthwiseConv2D
- Pointwise convolution (1×1 Conv2D)
- Global Average Pooling
- Dense classification layer
- Dropout regularization

## 📊 Dataset

The project uses the **CIFAR-10 dataset**, which contains:

- 60,000 color images
- Image dimensions: 32 × 32 × 3
- 50,000 training images
- 10,000 test images
- 10 different image classes

### CIFAR-10 Classes

- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

## 🛠️ Technologies & Libraries

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📁 Repository Structure

```text
CIFAR-10-Deep-Learning-Architectures/
│
├── cifar10(conv-nn).ipynb
├── cifar10 with VGG16.ipynb
├── cifar10 with depthwise.ipynb
│
└── README.md
```

## ⚙️ Model Training

All three implementations use:

- Sparse Categorical Crossentropy as the loss function
- Adam optimizer
- Early Stopping based on validation loss
- A maximum of 20 training epochs
- 10% validation split

The models are evaluated on the CIFAR-10 test set.

## 📈 Evaluation & Visualization

Each implementation includes:

- Test loss and accuracy
- Classification report
- Confusion matrix
- Training and validation accuracy curves
- Training and validation loss curves

These evaluation methods help analyze model performance and training behavior.

## 🚀 Getting Started
### 1. Install dependencies

```bash
pip install tensorflow numpy matplotlib seaborn scikit-learn
```

### 2. Run the notebooks

Open the notebooks using Jupyter Notebook or Google Colab and execute the cells.

The CIFAR-10 dataset will be loaded using TensorFlow/Keras.

## 🎯 Project Goals

- Explore different CNN architectures for image classification.
- Understand transfer learning using pretrained models.
- Investigate depthwise separable convolutions.
- Compare different feature extraction approaches.
- Analyze model performance using classification metrics and visualizations.

## 📄 License

This project is available for educational and research purposes.
