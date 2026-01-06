# Environmental Waste Detection using Computer Vision

## Overview
This project implements a computer vision–based image classification system to identify environmental waste categories using transfer learning. A pretrained ResNet18 model was fine-tuned to classify waste images into six categories.

## Dataset
The project uses a public waste classification dataset (e.g., TrashNet) containing images from the following categories:
- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

> Note: The dataset is not included in this repository due to size constraints.

## Methodology
- Image preprocessing and data augmentation
- Transfer learning using ResNet18
- Frozen backbone with a custom classification head
- Training and validation split (80/20)

## Results
- Validation Accuracy: **81.23%**
- Strong performance on paper and cardboard classes
- Confusion observed between visually similar classes such as plastic and glass
- Lower recall for trash class due to high intra-class variability

## Evaluation
Model performance was evaluated using:
- Accuracy
- Confusion matrix
- Precision, recall, and F1-score

## Limitations & Future Work
- Class imbalance affects minority classes
- Future improvements include fine-tuning deeper layers, class-weighted loss, and object detection approaches

## Tech Stack
- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib, Seaborn
- Scikit-learn

## Author
Faiza Kulsum
