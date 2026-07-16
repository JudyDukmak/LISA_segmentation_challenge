# Pediatric Brain MRI Segmentation

### RISE-MICCAI LISA 2025 Challenge

A deep learning project for automatic segmentation of pediatric brain structures from **ultra-low-field (0.064T) MRI** scans. This project was developed as part of the **RISE-MICCAI LISA 2025 Challenge**, focusing on accurate segmentation of the **hippocampus** and **basal ganglia** using modern medical image segmentation techniques.

---

## Project Overview

Accurate segmentation of brain structures is essential for pediatric neuroimaging and medical AI applications. This project builds an end-to-end medical image segmentation pipeline for processing volumetric MRI scans and predicting anatomical structures using deep learning.

The pipeline includes data preparation, preprocessing, augmentation, model training, evaluation, and visualization.

---

## Dataset

**RISE-MICCAI LISA 2025 Challenge**

* Pediatric ultra-low-field (0.064T) brain MRI
* 3D NIfTI (.nii.gz) volumes
* Expert-annotated hippocampus and basal ganglia masks
* Multi-class segmentation task

---

## Features

* 3D medical image preprocessing with MONAI
* NIfTI image and label processing
* Automatic image-mask matching
* Multi-class segmentation pipeline
* Patch-based sampling for volumetric training
* Data augmentation
* Attention U-Net implementation
* Dice-based optimization
* Visualization and quality-control tools

---

## Pipeline

1. Dataset preparation
2. Image-mask matching
3. MRI preprocessing
4. Data augmentation
5. Patch extraction
6. Attention U-Net training
7. Model validation
8. Segmentation visualization

---

## Model

* **Architecture:** Attention U-Net
* **Framework:** PyTorch + MONAI
* **Task:** Multi-class medical image segmentation
* **Loss:** Dice-based optimization

---

## Evaluation

The model was evaluated using standard medical image segmentation metrics, including:

* Dice Score
* Intersection over Union (IoU)
* Precision
* Sensitivity
* Specificity

---

## Tech Stack

* Python
* PyTorch
* MONAI
* NiBabel
* NumPy
* Matplotlib

---

## Repository Structure

```text
├── dataset/
├── notebooks/
├── preprocessing/
├── models/
├── training/
├── evaluation/
├── visualization/
├── utils/
├── requirements.txt
└── README.md
```

---

## Key Features

* End-to-end medical image segmentation pipeline
* 3D MRI preprocessing and augmentation
* Multi-class brain structure segmentation
* Attention U-Net implementation
* Automated visualization and quality-control workflow
* Modular and reproducible project structure

---

