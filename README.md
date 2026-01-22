# Image Classification with CNNs  
**Intel Natural Scenes Dataset**

## Overview
This project implements and compares two deep learning approaches for
multi-class image classification on the Intel Natural Scenes dataset:

- A **custom CNN trained from scratch**
- A **ResNet18 model using transfer learning**

The goal is to build a clean end-to-end computer vision pipeline,
from data exploration to model evaluation.

---

## Dataset
The Intel Natural Scenes dataset contains approximately **25,000 RGB images**
across six scene categories:
buildings, forest, glacier, mountain, sea, and street.

Predefined training and validation splits are used.

---

## Approach
- Image resizing to **150×150**
- Data augmentation on the training set
- Proper normalization for stable training
- Comparison between a custom CNN and a pretrained ResNet18

---

## Results
- The custom CNN provides a strong baseline
- Transfer learning with ResNet18 improves generalization and accuracy

---

## Tools
PyTorch · Torchvision · NumPy · Matplotlib

---









