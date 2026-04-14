# Nighttime Pedestrian Detection

A fusion of visual information and millimeter-wave radar for robust nighttime pedestrian detection. This project implements multiple detection algorithms, including Faster R-CNN, YOLOv5, and YOLOv6, enhanced with squeeze-attention models to improve detection accuracy in low-light conditions.

## Project Overview
This repository contains the Industry Oriented Mini Project (IOMP) for CMRCET. The core objective is to detect pedestrians at night using a combination of image processing and deep learning techniques.

### Key Features
- **Algorithm Implementations**: Faster R-CNN, YOLOv5 (with Attention), and YOLOv6.
- **Attention Mechanism**: Integrated squeeze-attention layers to focus on relevant features in noisy/dark frames.
- **Kalman Filtering**: Used for tracking and bounding box location correction.
- **GUI**: Built-in Tkinter interface for easy dataset loading, preprocessing, training, and testing.

## Technologies Used
- **Python 3.x**
- **TensorFlow / Keras**
- **OpenCV**
- **Tkinter**
- **Scikit-learn**
- **Matplotlib / Seaborn**

## How to Run
1. Ensure you have the required dependencies installed.
2. Run the application using:
   ```bash
   python Main.py
   ```
3. Use the GUI to:
   - Load the Dataset
   - Preprocess images
   - Train or test the detection models

## Repository Structure
- `Main.py`: The entry point for the application and GUI.
- `Attention.py`: Implementation of the attention layer.
- `model/`: Contains training history and metadata (weights excluded due to size).
- `.gitignore`: Configured to exclude datasets and large model files.

---
*Developed for CMRCET - Industry Oriented Mini Project (IOMP).*
