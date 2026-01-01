# ✍️ OmniWrite: Multilingual Handwritten Character Recognition

OmniWrite is a multilingual handwritten character recognition system that identifies Sindhi, Urdu, English characters, and Digits using classical machine learning and deep learning techniques. 

The project was developed as part of the Artificial Neural Networks (ANN) course and focuses on building a robust, extensible foundation for future multilingual OCR systems.

---

## 📚 Table of Contents
* [Overview](#1-overview)
* [Features](#2-features)
* [Dataset](#3-dataset)
* [Label Format (TSV)](#4-label-format-tsv)
* [System Pipeline](#5-system-pipeline)
* [Models Used](#6-models-used)
* [CNN Architecture](#7-cnn-architecture)
* [Training Configuration](#8-training-configuration)
* [Evaluation & Results](#9-evaluation--results)
* [Folder Structure](#10-folder-structure)
* [Challenges & Limitations](#11-challenges--limitations)
* [Future Improvements](#12-future-improvements)
* [Author](#13-author)

---

## 1. Overview
OmniWrite is designed to recognize individual handwritten characters across multiple scripts:
* **Sindhi** (52 characters)
* **Urdu** (36 characters)
* **English** (26 characters)
* **Digits** (0–9)

All datasets are combined into a single unified model with **94 classes**, enabling multilingual handwritten recognition in one system.

## 2. Features
* Multilingual handwritten character recognition
* Supports 94 total classes
* Comparison of SVM, Logistic Regression, and CNN
* Extensive data augmentation
* TSV-based flexible labeling system
* End-to-end pipeline from raw images to evaluation

## 3. Dataset
* **Total Images:** 6,200
* **Image Size:** 48 × 48 (grayscale)
* **Contributors:** ~50 individuals
* **Writing Styles:** Neat to messy handwriting

### Dataset Breakdown
| Script   | Classes |
|----------|---------|
| Sindhi   | 52      |
| Urdu     | 36      |
| English  | 26      |
| Digits   | 10      |
| **Total**| **94**  |

## 4. Label Format (TSV)
Example (`abc.tsv`):
1.png    A
2.png    B
3.png    C
...
26.png   Z


- First column: image filename
- Second column: character label

## 5. System Pipeline
- Load image paths and TSV labels
- Convert images to grayscale
- Resize images to 48 × 48
- Normalize pixel values (0–1)
- Encode labels using LabelEncoder
- Train-test split (80% / 20%)
- Apply data augmentation
- Train SVM, Logistic Regression, and CNN
- Evaluate using accuracy, precision, recall, and F1-score

## 6. Models Used
### Classical Machine Learning
- Support Vector Machine (Linear Kernel)
- Logistic Regression
- Note: These models require flattened image vectors.

### Deep Learning
- Convolutional Neural Network (CNN)
- Automatically learns spatial features from images.
- Achieved the best performance.

## 7. CNN Architecture

| Layer      | Description                  |
|------------|------------------------------|
| Input      | 48 × 48 × 1                  |
| Conv2D     | 32 filters, 3×3, ReLU         |
| MaxPooling | 2×2                          |
| Conv2D     | 64 filters, 3×3, ReLU         |
| MaxPooling | 2×2                          |
| Conv2D     | 128 filters, 3×3, ReLU        |
| MaxPooling | 2×2                          |
| Flatten    | —                            |
| Dense      | 256 neurons, ReLU            |
| Dropout    | 0.3                          |
| Output     | Softmax (94 classes)         |

## 8. Training Configuration

| Parameter      | Value                          |
|----------------|--------------------------------|
| Optimizer      | Adam                           |
| Loss Function  | Categorical Crossentropy       |
| Batch Size     | 64                             |
| Epochs         | 20                             |
| Augmentation   | Rotation, Shift, Zoom, Shear   |

## 9. Evaluation & Results

### Classical Models Performance

| Model               | Precision | Recall  | F1-score |
|---------------------|-----------|---------|----------|
| SVM                 | 0.4179    | 0.4113  | 0.4032   |
| Logistic Regression | 0.4183    | 0.3992  | 0.3921   |

### CNN Performance

| Metric             | Value    |
|--------------------|----------|
| Precision          | 85.94%   |
| Recall             | 84.76%   |
| F1-score           | 84.51%   |
| Training Accuracy  | 96.99%   |
| Testing Accuracy   | 84.76%   |

✅ CNN significantly outperformed classical models. 
⚠️ Some overfitting observed due to high training accuracy.

## 10. Folder Structure
OmniWrite/
├── OmniWrite.ipynb
├── Digits.ipynb
├── English.ipynb
├── Sindhi.ipynb
├── Urdu.ipynb
├── README.md
└── Dataset/
   ├── abc/
   ├── digits/
   ├── sindhi/
   ├── urdu/
   ├── abc.tsv
   ├── digits.tsv
   ├── sindhi.tsv
   └── urdu.tsv


## 11. Challenges & Limitations
- High number of classes increases complexity.
- Overfitting due to limited dataset size.
- Recognition limited to isolated characters (no word-level recognition).

## 12. Future Improvements
- Extend to full OCR (words and sentences).
- Increase dataset size and diversity.
- Apply Batch Normalization.
- Use Transfer Learning.
- Build a GUI or web app (Streamlit / Flask).

## 13. Author
Ali Sahito  
AI Student
GitHub: alisahito17
