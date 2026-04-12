#  Traffic Sign Image Classification using CNN (BTSD)

##  Description

This project focuses on image classification of traffic signs using deep learning techniques. The dataset used is the Belgian Traffic Sign Dataset (BTSD), and multiple pre-trained Convolutional Neural Network (CNN) models are fine-tuned to achieve high classification accuracy.

The project demonstrates the use of transfer learning, data augmentation, and hyperparameter tuning to improve model performance.


##  Dataset

* Dataset: Belgian Traffic Sign Dataset (BTSD)
* Source: https://btsd.ethz.ch/shareddata/
* Data split:

  * Training: 70%
  * Validation: 15%
  * Testing: 15%


##  Objectives

* Classify traffic sign images accurately
* Apply transfer learning using pre-trained CNN models
* Improve performance using data augmentation
* Tune hyperparameters using validation data


##  Technologies Used

* Python
* PyTorch
* NumPy
* Matplotlib
* Google Colab

##  Methodology

### 1. Data Preprocessing

* Images resized to 224×224
* Dataset split into train/validation/test sets

### 2. Data Augmentation

* Random rotation
* Horizontal flip
* Brightness adjustment

### 3. Models Used

Pre-trained on ImageNet:

* ResNet18
* VGG16
* MobileNetV2

### 4. Fine-Tuning

* Frozen initial layers
* Last layers retrained for classification task

### 5. Hyperparameter Tuning

* Learning rate
* Batch size
* Number of epochs
* Selected based on validation accuracy


##  Training

* Loss function: CrossEntropyLoss
* Optimizer: Adam
* Training performed on GPU (Colab)



##  Sample Outputs

* Accuracy curves
* Loss curves
* Confusion matrix

## 📊 Results

| Model        | Validation Accuracy | Test Accuracy |
|--------------|-------------------|--------------|
| CNN Model    | 93.5%             | 96%          |



##  Run on Colab

https://colab.research.google.com/drive/1zI61f172W3pH9FBSdHVTIF-5pU4wIknN?usp=sharing


##  Key Features

* Transfer learning with pre-trained CNNs
* Data augmentation for improved generalization
* Hyperparameter tuning using validation set
* Performance comparison across models

##  Course

Image and Video Processing for Autonomous Driving
