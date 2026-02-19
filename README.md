# Brain Tumor MRI Classification

## Project Overview
This project uses EfficientNetB0 with transfer learning to classify brain MRI images into:
- Glioma
- Meningioma
- Pituitary
- No Tumor

## Methodology
- Pretrained EfficientNetB0 (ImageNet)
- Replaced final classification layer
- Stage 1: Feature Extraction
- Stage 2: Fine-Tuning
- CrossEntropyLoss
- Adam optimizer

## Results
Validation Accuracy: 95%
Test Accuracy: 90%

## Technologies
- PyTorch
- Torchvision
- Scikit-learn
