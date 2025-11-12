# MNIST Neural Network from Scratch

A complete neural network implementation built from the ground up using only NumPy to recognize handwritten digits. No machine learning frameworks used, just pure mathematics and Python.

## What This Project Does

This project demonstrates how neural networks actually work by building one completely from scratch. It takes handwritten digit images from the famous MNIST dataset and learns to recognize them with impressive accuracy

## Key Features

- Built entirely with NumPy - no TensorFlow, PyTorch, or other ML frameworks
- Implements forward propagation, backpropagation, and gradient descent from first principles
- Processes raw MNIST data files in their original IDX format
- Achieves good accuracy on handwritten digit recognition
- Includes functions to save/load trained models and classify new images

## How It Works

The neural network has three layers:
- **Input Layer**: 784 neurons (28×28 pixels)
- **Two Hidden Layer**: 128 and 64 neurons with ReLU activation  
- **Output Layer**: 10 neurons with softmax activation (digits 0-9)

## Results

After training for 50 epochs, the network achieves:
- **Training Accuracy**: 100%
- **Test Accuracy**: 97.9%

## Why Build From Scratch?

While modern frameworks make building neural networks easier, implementing one from scratch provides deep understanding of:
- How backpropagation actually works
- The mathematics behind gradient descent  
- The importance of weight initialization
- How activation functions affect learning
