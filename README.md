Fashion MNIST Image Classification
This repository contains two Jupyter notebooks that demonstrate how to build and train deep learning models to classify clothing items from the Fashion MNIST dataset.

Dataset Overview
Both notebooks use the Fashion MNIST dataset:


Size: 70,000 grayscale images (60,000 training, 10,000 test).


Resolution: 28x28 pixels.


Categories: 10 classes (T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, and Ankle boot).

File Descriptions
1. Image Classification Model from Scratch
This notebook focuses on the fundamental concepts of building a neural network for image classification.

Goal: Introduction to deep learning workflows.


Workflow: Includes data loading, normalization (scaling pixel values to a 0-1 range), and basic model definition.


Framework: Built using TensorFlow and Keras.

2. CNN for Image Classification
This notebook explores a more advanced architecture specifically designed for visual data.

Goal: Achieve higher accuracy (over 90%) using Convolutional Neural Networks (CNNs).

Key Features:


Data Preparation: Adds a channel dimension (28x28 to 28x28x1) to prepare grayscale images for convolutional layers.


Architecture: Implements convolutional layers to extract spatial features from the images.


Evaluation: Uses custom functions to plot loss and accuracy curves to monitor training performance.

Requirements
Python 3

TensorFlow / Keras

NumPy

Pandas

Matplotlib

Usage
Open either notebook in Google Colab or a local Jupyter environment.

Run the cells sequentially to load the data, build the model, and evaluate performance.

The CNN notebook is recommended for achieving the best classification results.