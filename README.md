Traffic Sign Recognition System

Project Overview

The Traffic Sign Recognition System is a Computer Vision and Deep Learning project developed using a Convolutional Neural Network (CNN) to recognize and classify traffic signs.

The model is trained on the German Traffic Sign Recognition Benchmark (GTSRB) dataset, which consists of 43 different traffic sign classes.

The system takes traffic sign images as input and predicts their corresponding categories using a trained deep learning model.

Objectives

Develop a traffic sign classification system using Deep Learning.

Train a CNN model using the GTSRB dataset.

Recognize and classify 43 different traffic sign categories.

Understand practical applications of Computer Vision and CNNs.

Technologies Used

Python

TensorFlow and Keras

OpenCV

NumPy

Pandas

Matplotlib

Google Colab

Dataset

German Traffic Sign Recognition Benchmark (GTSRB)

The GTSRB dataset contains images belonging to 43 different traffic sign classes. It is used to train and evaluate the proposed CNN model.

Dataset: https://benchmark.ini.rub.de/gtsrb_dataset.html

Model Architecture

The project uses a Convolutional Neural Network (CNN) with the following architecture:

Input Layer: Accepts 32 × 32 RGB images.

Convolutional Layer: Extracts important image features.

ReLU Activation: Introduces non-linearity.

Max Pooling: Reduces feature dimensions.

Flatten Layer: Converts feature maps into a one-dimensional vector.

Dense Layer: Learns classification patterns.

Dropout Layer: Helps prevent overfitting.

Output Layer: Uses Softmax activation to classify 43 traffic sign categories.
