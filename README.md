# Feature Extraction: HOG, LBP, and CNN 👁️💻

This repository contains implementations and comparisons of traditional computer vision feature extraction techniques alongside modern deep learning approaches for image classification and feature analysis.

---

## 📌 Featured Techniques

### 1. Histogram of Oriented Gradients (HOG)
* Captures edge directions and local shape information.
* Evaluates gradient magnitude and orientation across localized cell grids.
* Highly effective for structural analysis and object detection tasks (e.g., human detection).

### 2. Local Binary Patterns (LBP)
* Extracts fine-grained surface and texture details.
* Measures relative intensity variations between a central pixel and its circular neighborhood.
* Robust against monotonic illumination changes.

### 3. Convolutional Neural Networks (CNN)
* Extracts hierarchical feature maps directly from raw pixel data.
* Combines low-level features (edges, textures) into high-level semantic representations.
* Applied for feature vector extraction and end-to-end image classification.

---

## 🛠️ Requirements & Setup

Ensure you have Python 3.8+ installed along with the required libraries:

```bash
pip install numpy opencv-python scikit-image matplotlib torch torchvision
