# 🩺 AI-Powered Retinal Disease Diagnostic Assistant with Vision Transformer

<p align="center">
  <img src="Arch_final.jpeg" alt="Hybrid CNN Transformer Architecture" width="1000"/>
</p>

<p align="center">
<b>Early Detection of Retinal Diseases using Hybrid EfficientNetV2-S and Vision Transformer</b>
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.10-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

</p>

---

# 📖 Overview

Retinal diseases such as **Diabetic Retinopathy, Glaucoma, Retinal Detachment, and Macular Disorders** are among the leading causes of blindness worldwide. Early diagnosis plays a vital role in preventing irreversible vision loss.

This project presents an **AI-powered Retinal Disease Diagnostic Assistant** that combines the strengths of **Convolutional Neural Networks (CNNs)** and **Vision Transformers (ViT)** for accurate multi-class retinal disease classification.

The proposed hybrid architecture utilizes **EfficientNetV2-S** as the feature extractor and a lightweight **Transformer Encoder** to capture global contextual information from retinal fundus images.

---

# ✨ Features

- Hybrid CNN + Vision Transformer architecture
- Multi-class retinal disease classification
- Detects **10 retinal diseases**
- Transfer Learning using EfficientNetV2-S
- Data preprocessing using CLAHE
- Class balancing using augmentation
- Explainable AI with Grad-CAM
- Comparison with ResNet50 and DenseNet121
- Two-phase transfer learning strategy

---

# 🏗 Model Architecture

The proposed model combines the local feature extraction capability of **EfficientNetV2-S** with the global attention mechanism of **Vision Transformers**.

<p align="center">
  <img src="Arch_final.jpeg" alt="Architecture" width="1000"/>
</p>

### Architecture Workflow

```
Fundus Image
      │
      ▼
Preprocessing
(CLAHE + Denoising + Normalization)
      │
      ▼
EfficientNetV2-S Backbone
(Local Feature Extraction)
      │
      ▼
Feature Map
      │
      ▼
Patch Embedding
      │
      ▼
Transformer Encoder
(Self Attention)
      │
      ▼
CLS Token
      │
      ▼
Dense Classification Layer
      │
      ▼
10 Disease Predictions
```

---

# 📂 Repository Structure

```
AI-Powered-Retinal-Disease-Diagnostic-Assistant-with-Vision-Transformer/

│── Arch_final.jpeg
│── Phase1.jpeg.jpg
│── eye-diseases-detection.ipynb
│── mobilenet-vit.ipynb
│── densenet-eye-detection2.ipynb
│── efficientnet-b0.ipynb
│── README.md
```

---

# 🩺 Diseases Detected

The model classifies the following retinal diseases:

- Central Serous Chorioretinopathy (CSC)
- Diabetic Retinopathy
- Disc Edema
- Glaucoma
- Healthy Retina
- Macular Scar
- Myopia
- Pterygium
- Retinal Detachment
- Retinitis Pigmentosa

---

# 📊 Dataset

**Dataset Source**

Eye Disease Image Dataset (Mendeley)

| Description | Count |
|-------------|------:|
| Original Images | 5,335 |
| Augmented Images | 16,242 |
| Total Images | **21,577** |
| Disease Classes | 10 |

---

# 🖼 Image Preprocessing

Before training, every retinal image undergoes:

- Image resizing (224 × 224)
- Pixel normalization
- CLAHE enhancement
- Denoising
- Random Rotation
- Horizontal & Vertical Flip
- Random Zoom
- Brightness & Contrast Adjustment
- Oversampling of minority classes

---

# 🤖 Models Implemented

## 1️⃣ EfficientNetV2-S + Vision Transformer (Proposed)

- EfficientNetV2-S Backbone
- Transformer Encoder
- Patch Embedding
- AdamW Optimizer
- Cross Entropy Loss
- Dropout
- Early Stopping

---

## 2️⃣ ResNet50

Transfer Learning based CNN model used as the first baseline.

---

## 3️⃣ DenseNet121

Transfer Learning based DenseNet model used as the second baseline.

---

# 📈 Results

| Model | Accuracy | Macro F1 |
|---------|---------:|---------:|
| ResNet50 | 86% | 0.89 |
| DenseNet121 | 88–90% | ~0.89 |
| **EfficientNetV2-S + Vision Transformer** | **93%** | **0.93** |

### Performance Highlights

- Highest Accuracy : **93%**
- Better Generalization
- Robust under Class Imbalance
- Superior Feature Learning
- Explainable Predictions using Grad-CAM

---

# 🔥 Explainable AI

To improve transparency and interpretability, **Grad-CAM** was employed.

Grad-CAM highlights retinal regions responsible for predictions, allowing clinicians to verify that the model focuses on medically relevant structures.

---

# 🛠 Technologies Used

### Programming Language

- Python

### Deep Learning

- TensorFlow
- PyTorch
- EfficientNetV2-S
- Vision Transformer (ViT)

### Data Processing

- NumPy
- Pandas
- OpenCV
- Scikit-learn

### Visualization

- Matplotlib
- Grad-CAM

---

# 🚀 Getting Started

## Clone Repository

```bash
git clone https://github.com/SriBhuvanaSankar/-AI-Powered-Retinal-Disease-Diagnostic-Assistant-with-Vision-Transformer.git
```

Move into the project directory

```bash
cd -AI-Powered-Retinal-Disease-Diagnostic-Assistant-with-Vision-Transformer
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

or

```bash
pip install tensorflow torch torchvision timm opencv-python scikit-learn pandas matplotlib numpy
```

---

## Run Notebook

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open any notebook

```
eye-diseases-detection.ipynb
```

or

```
mobilenet-vit.ipynb
```

---

# 📷 Sample Output

The model predicts one of the 10 retinal diseases along with confidence scores.

Future versions will also include:

- Disease Probability
- Grad-CAM Heatmaps
- Clinical Interpretation

---

# 🎯 Future Work

- Web Application using Flask/FastAPI
- Mobile Application
- ONNX Deployment
- TensorRT Optimization
- Real-time Hospital Integration
- Self-Supervised Pretraining
- Multi-center Clinical Validation

---

# 👨‍💻 Author

**Sri Bhuvana Sankar T**

Computer Science and Engineering

Amrita Vishwa Vidyapeetham

📧 sri692004@gmail.com

GitHub:
https://github.com/SriBhuvanaSankar

---

# 📚 Citation

If you use this work in your research, please cite:

```
Sri Bhuvana Sankar T,
Multi-Class Early Detection of Retinal Diseases
from Fundus Images using Hybrid CNN Models,
Amrita Vishwa Vidyapeetham.
```

---

# ⭐ Show Your Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub.

It helps others discover the project and motivates further improvements.

---

## 📄 License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute it for educational and research purposes.
