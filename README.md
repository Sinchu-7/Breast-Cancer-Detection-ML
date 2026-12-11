# 🎗️ Breast Cancer Detection Using Deep Learning

### Histopathological Image Classification | Python | TensorFlow | MobileNetV2

An educational deep learning project that classifies breast histopathological images into **Benign** and **Malignant** categories using Transfer Learning with MobileNetV2.

> ⚠️ **Disclaimer:** This project is developed strictly for educational and research purposes. It is not a medical diagnostic tool and must not be used for clinical diagnosis, treatment decisions, or patient care.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Technologies Used](#-technologies-used)
- [Dataset](#-dataset)
- [Model Development](#-model-development)
- [Dataset Preparation and Validation](#-dataset-preparation-and-validation)
- [Dataset Distribution](#-dataset-distribution)
- [Model Performance](#-model-performance)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)
- [Application Modules](#-application-modules)
- [Testing](#-testing)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 📌 Project Overview

Breast cancer is one of the most common cancers worldwide. Histopathological image analysis plays an important role in examining tissue samples and identifying abnormalities.

This project explores the application of **Deep Learning and Computer Vision** for binary classification of breast histopathological images.

The system uses **MobileNetV2**, a pretrained convolutional neural network (CNN), to extract meaningful image features and classify tissue images into two categories:

- **Benign:** Non-cancerous tissue samples.
- **Malignant:** Cancerous tissue samples.

The project combines transfer learning, patient-wise dataset splitting, model evaluation, dataset validation, and a web-based prediction interface to demonstrate an end-to-end deep learning workflow.

### Project Objectives

- Develop a deep learning model for histopathological image classification.
- Apply transfer learning using pretrained MobileNetV2 weights.
- Prevent patient-level data leakage during dataset splitting.
- Evaluate classification performance using standard ML metrics.
- Build an interactive web application for image analysis.
- Provide an accessible dashboard for reviewing experimental predictions.

---

## ✨ Key Features

### Deep Learning and Classification
- Binary classification of Benign and Malignant tissue images.
- Transfer learning using MobileNetV2.
- Image preprocessing and feature extraction.
- Fine-tuning of selected pretrained layers.
- Class-weighted model training.
- Model evaluation using classification metrics.

### Dataset Management
- Patient-wise training, validation, and testing splits.
- Dataset statistics and class distribution analysis.
- Magnification-level distribution analysis.
- Dataset filename and directory structure validation.
- JSON split-file integrity validation.
- Duplicate image path detection.
- Patient leakage detection.
- Structured logging for dataset operations.

### Web Application
- Interactive Vite frontend.
- FastAPI-based prediction service.
- Image upload and classification.
- Dark-themed research workspace.
- Demo sign-in page with animated galaxy starfield.
- Responsive and accessible interface.
- Reduced-motion-aware login animation.
- Browser-local analysis history.
- Individual and bulk PDF report export.
- Model performance dashboard.
- Profile-photo upload and sign-out functionality.

### Backend and Security
- FastAPI health and model-information endpoints.
- Image prediction API.
- PNG/JPEG file validation.
- Upload size limit of 10 MB.
- Image pixel-count validation.
- Lazy TensorFlow and model loading.
- Non-blocking model inference using worker threads.
- Automated backend and dataset tests.

---

## 🧰 Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Model Architecture | MobileNetV2 |
| Data Processing | NumPy, Pandas |
| Machine Learning | Scikit-learn |
| Image Processing | Pillow |
| Data Visualization | Matplotlib, Seaborn |
| Frontend | Vite, JavaScript, HTML, CSS |
| Backend | FastAPI |
| Model Deployment | TensorFlow, FastAPI |
| Testing | Pytest |
| Logging | Python Logging |
| Version Control | Git, GitHub |

---

## 📂 Dataset

**Dataset:** BreakHis – Breast Cancer Histopathological Database

The project uses the BreakHis dataset, which contains histopathological images of benign and malignant breast tumor tissues at different magnification levels.

### Dataset Information

| Description | Details |
|---|---:|
| Total Images | 7,909 |
| Unique Patients | 82 |
| Benign Images | 2,480 |
| Malignant Images | 5,429 |
| Image Dimensions | 224 × 224 pixels |
| Magnification Levels | 40X, 100X, 200X, 400X |

The dataset is organized for binary classification.

**Note:** The dataset is not included in this repository. Download the BreakHis dataset separately and extract it before executing the dataset preparation scripts.

---

## ⚙️ Model Development

The project uses **MobileNetV2 Transfer Learning** to classify breast histopathological images.

MobileNetV2 is a lightweight CNN architecture originally pretrained on ImageNet. Its pretrained feature extraction layers are adapted for the binary classification task.

### Model Development Workflow

1. Dataset collection and inspection.
2. Image organization and preprocessing.
3. Patient-wise training, validation, and testing split.
4. Image resizing to 224 × 224 pixels.
5. Loading pretrained MobileNetV2 ImageNet weights.
6. Replacing the original classification head with a binary classification head.
7. Training with class weights to address class imbalance.
8. Evaluating the model using held-out test data.
9. Fine-tuning selected pretrained layers.
10. Integrating the trained model with the FastAPI backend.
11. Deploying an interactive frontend for image predictions.

### Why Patient-Wise Splitting?

Multiple images may belong to the same patient. Random image-level splitting can allow images from the same patient to appear in training and testing datasets.

This can lead to data leakage and overly optimistic evaluation results.

Patient-wise splitting ensures that images belonging to a particular patient remain within a single dataset partition, helping provide a more reliable evaluation.

---

## 📊 Dataset Distribution

### Class Distribution

| Class | Images | Percentage |
|---|---:|---:|
| Benign | 2,480 | 31.36% |
| Malignant | 5,429 | 68.64% |
| **Total** | **7,909** | **100%** |

### Magnification Distribution

| Magnification | Images | Percentage |
|---|---:|---:|
| 40X | 1,995 | 25.22% |
| 100X | 2,081 | 26.31% |
| 200X | 2,013 | 25.45% |
| 400X | 1,820 | 23.01% |
| **Total** | **7,909** | **100%** |

### Patient-Wise Dataset Split

| Dataset | Images | Patients |
|---|---:|---:|
| Training | 5,059 | 53 |
| Validation | 1,258 | 13 |
| Testing | 1,592 | 16 |
| **Total** | **7,909** | **82** |

---

## 🔍 Dataset Preparation and Validation

The project provides dedicated Python utilities for preparing, inspecting, and validating the dataset.

### 1. Dataset Preparation

```bash
python -m src.prepare_image_dataset
```

Responsibilities:
- Organizes histopathological images.
- Creates patient-wise training, validation, and testing splits.
- Generates structured split information.

### 2. Dataset Statistics

```bash
python -m src.dataset_statistics
```

Generates:
- Total number of images.
- Number of unique patients.
- Benign and malignant image distribution.
- Magnification-level distribution.
- Class percentages.
- Magnification percentages.

### 3. Split JSON Validation

```bash
python -m src.split_validation
```

Validates:
- Required JSON fields.
- Valid class names and labels.
- Duplicate image paths.
- Patient leakage between splits.
- Missing or invalid split files.

---

## 📈 Model Performance

The original MobileNetV2 model achieved the following experimental results on the held-out test split.

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 69.54% |
| Precision | 85.62% |
| Recall | 67.39% |
| F1-Score | 75.42% |

### Performance Metric Explanation

- **Accuracy:** Measures the overall percentage of correctly classified images.
- **Precision:** Measures how many images predicted as positive belong to the positive class.
- **Recall:** Measures how many actual positive images were correctly identified.
- **F1-Score:** Represents the harmonic mean of precision and recall.

**Important Evaluation Note:** These results represent experimental performance from the current model. The test split was also used to compare the fine-tuned model. Therefore, it should not be considered an untouched final test set for future model selection. Further evaluation using an independent patient-level test dataset is recommended.

These results must not be interpreted as evidence of clinical diagnostic accuracy.

---

## 🗂️ Project Structure

```text
Breast-Cancer-Detection-ML/
│
├── backend/
│   ├── main.py
│   └── package.json
│
├── frontend/
│   ├── index.html
│   ├── package.json
│   └── src/
│       ├── main.js
│       └── style.css
│
├── src/
│   ├── load_dataset.py
│   ├── inspect_dataset.py
│   ├── data_preprocessing.py
│   ├── train_model.py
│   ├── evaluate_model.py
│   ├── predict.py
│   ├── dataset_config.py
│   ├── prepare_image_dataset.py
│   ├── dataset_statistics.py
│   ├── split_validation.py
│   ├── train_image_model.py
│   ├── evaluate_image_model.py
│   └── finetune_image_model.py
│
├── notebooks/
│
├── tests/
│   ├── test_backend_api.py
│   ├── test_image_dataset.py
│   ├── test_dataset_statistics.py
│   └── test_split_validation.py
│
├── docs/
├── data/
├── models/
├── reports/
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🚀 Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Python 3.10 or a compatible project-supported version.
- Node.js and npm.
- Git.
- VS Code (recommended).

### Step 1: Clone the Repository

```bash
git clone https://github.com/Sinchu-7/Breast-Cancer-Detection-ML.git
```

### Step 2: Navigate to the Project

```bash
cd Breast-Cancer-Detection-ML
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 5: Install Python Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Step 6: Install Frontend Dependencies

```bash
cd frontend
npm install
cd ..
```

### Step 7: Download and Prepare the Dataset

Download the BreakHis dataset, extract it, and configure the dataset path if required.

Run:

```bash
python -m src.prepare_image_dataset
```

### Step 8: Train the Model

```bash
python -m src.train_image_model
```

### Step 9: Evaluate the Model

```bash
python -m src.evaluate_image_model
```

---

## 🖥️ Running the Application

On Windows, execute the following command from the repository root:

```powershell
.\start.bat
```

The launcher starts the FastAPI backend and Vite frontend in separate windows and opens the workspace in your browser.

It uses the project's `venv` or `.venv` environment when available; otherwise, it uses Python available on the system PATH.

### Application URLs

| Component | URL |
|---|---|
| Frontend | http://127.0.0.1:5173 |
| Backend API | http://127.0.0.1:8000 |
| API Documentation | http://127.0.0.1:8000/docs |

### Model Requirements

For image predictions, the trained model must be available at:

```text
models/breast_histopathology_mobilenetv2.keras
```

**Note:** Trained model weights are not included in this repository.

The backend starts without immediately loading TensorFlow or the model. TensorFlow and the trained model are loaded when the first prediction request is received.

Model loading and inference execute in a worker thread to avoid blocking the asynchronous request loop.

---

## 🔌
