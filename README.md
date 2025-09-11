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

# 📂 Project Structure

