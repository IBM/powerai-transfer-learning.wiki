# Image Recognition Training with PowerAI Notebooks
## Use transfer learning to leverage the TensorFlow Inception model and create your own image classifier using a PowerAI Jupyter notebook

This journey will teach developers to, in a single sitting, retrain the Inception model to create a custom classifier based on an example dataset using a PowerAI Jupyter notebook. PowerAI virtualization software through Nimbix can provide a 30% speed increase in running unsupervised learning iterations over non-Power architecture when using NVIDIA GPUs and CUDA.

# Offering Type

Cognitive

# Introduction

Built for developers that are looking to leverage IBM's new PowerAI offering. In this developer journey we will use a Jupyter notebook to showcase an example of transfer learning with TensorFlow's Inception model on IBM Power8 systems. The notebook will focus on creating a custom classifier to recognize houses with pools vs houses without pools from JPEG images.

When the reader has completed this journey, they will understand how to:

* Load and run a Jupyter notebook with Nimbix and PowerAI
* Use transfer learning to leverage the Inception model and create custom classifier from a set of images
* Test and demonstrate the resulting classifier

The intended audience for this journey is application developers who need to efficiently build powerful deep learning applications, but who may not have an abundance of time or data science experience.

# Author

Mark Sturdevant

# Code

* https://github.com/IBM/powerai-transfer-learning

# Demo

* N/A

# Video

* https://www.youtube.com/watch?v=S3jdmKrERrE

# Overview

Transfer learning is the process of taking a pre-trained model (the weights and parameters of a network that has been trained on a large dataset by somebody else) and “fine-tuning” the model with your own dataset. The idea is that this pre-trained model will act as a feature extractor. You will remove the last layer of the network and replace it with your own classifier (depending on what your problem space is). You then freeze the weights of all the other layers and train the network normally (Freezing the layers means not changing the weights during gradient descent/optimization). For this experiment we used Google's Inception-V3 pretrained model for Image Classification. This model consists of two parts:

Feature extraction part with a convolutional neural network.
Classification part with fully-connected and softmax layers.
The pre-trained Inception-v3 model achieves state-of-the-art accuracy for recognizing general objects with 1000 classes. The model extracts general features from input images in the first part and classifies them based on those features in the second part. We will use this pre-trained model and re-train it it to classify houses with or without swimming pools.

# Flow

![](https://github.com/IBM/powerai-transfer-learning/blob/master/doc/source/images/architecture.png)

1. The developer loads the provided notebook, which is run on a PowerAI system.
2. A provided example dataset demonstrates a use case of recognizing images of houses with pools vs. houses without pools.
3. The notebook uses TensorFlow's Inception model and retraining example to leverage the existing model and build a custom classifier.
4. Lastly, the notebook compares results using the original model and the new model.

# Included components

* [IBM Power AI](https://www.ibm.com/ms-en/marketplace/deep-learning-platform): A software platform that includes the most popular machine learning frameworks with IBM Power Systems.
* [IBM Power Systems](https://www-03.ibm.com/systems/power/): IBM Power Systems is IBM's Power Architecture-based server line, built with open technologies and designed for mission-critical applications.
* [Nimbix Cloud Computing Platform](https://www.nimbix.net/): An HPC & Cloud Supercomputing platform enabling engineers, scientists & developers, to build, compute, analyze, and scale simulations in the cloud

# Featured technologies

* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.
* [Tensorflow](https://www.tensorflow.org/): An open source software library for numerical computation using data flow graphs.

# Blog

* TBD

# Links

* [Tensorflow Tutorials](https://www.tensorflow.org/tutorials/image_retraining) How to Retrain Inception's Final Layer for New Categories