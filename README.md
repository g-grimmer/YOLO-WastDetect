# YOLO-WastDetect

This repository provides the weights and scripts of YOLO models tested in the study *A Geometric and Deep Learning Reproducible Pipeline for Monitoring Floating Anthropogenic Debris in Urban Rivers Using In Situ Camera*.

It includes several variants of **YOLOv5, YOLOv8, and YOLOv11**, trained to detect three classes:
- anthropogenic debris  
- natural debris  
- non-debris materials  

These models are part of a reproducible methodology to **monitor riverine anthropogenic debris pollution with in situ cameras**, with applications ranging from **embedded devices (Raspberry Pi)** to **GPU server environments**.

# 🚀 Features

- Models architecture: **YOLOv5-n & -m, YOLOv8-n & -m, YOLOv11-n & -m**
- Models weights
- Training code

# 🧠 Model Architecture

The structure is divided into three main components: the backbone, responsible for extracting hierarchical features from the input image using a series of convolutional and pooling layers; the neck, which enhances feature aggregation across different scales (often using modules such as PANet or FPN in recent versions); and the head, which performs final object detection by predicting bounding boxes, objectness scores, and class probabilities. While the figure reflects a simplified backbone resembling early YOLO versions, the general structure remains consistent across modern versions such as YOLOv5, YOLOv8, and YOLOv11, with architectural refinements aimed at improving speed and accuracy.

![YOLO architecture](FIGURES/fig4.yolo_archi.png)

## ⚙️ Training Hyperparameters

The YOLO models in this repository were trained with the following configuration:

- **General**
  - `epochs`: 200  
  - `batch`: 32  
  - `imgsz`: 1280  
  - `device`: [0, 1] (2 GPUs)  
  - `workers`: 8  

- **Data**
  - `data`: `train3.yaml` (the dataset will be made available later)  

- **Augmentations**
  - `flipud`: 0.5  
  - `fliplr`: 0.5  
  - `mosaic`: 1.0  
  - `hsv_h`: 0.015  
  - `hsv_s`: 0.7  
  - `hsv_v`: 0.4  
  - `perspective`: 0.0005  
  - `scale`: 0.5  
  - `shear`: 0.0  
  - `translate`: 0.1  

- **Optimization**
  - `lr0`: 0.001  
  - `lrf`: 0.2  
  - `momentum`: 0.937  
  - `weight_decay`: 0.0005  

- **Callbacks**
  - `patience`: 10 (early stopping if validation does not improve)  
  - `cos_lr`: True (cosine learning rate scheduler)  

---

## 📜 Citation
If you use this work, please cite:

```
@article{grimmer2025debris,
title = {A geometric and deep learning reproducible pipeline for monitoring floating anthropogenic debris in urban rivers using in situ camera},
journal = {Submitted},
volume = {},
pages = {},
year = {2025},
issn = {},
doi = {},
url = {},
author = {Gauthier Grimmer and Romain Wenger and Clément Flint and Germain Forestier and Gilles Rixhon and Valentin Chardon}
}

```
