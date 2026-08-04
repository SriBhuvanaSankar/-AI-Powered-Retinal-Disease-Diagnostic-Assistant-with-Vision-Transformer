# 👁️ AI-Powered Retinal Disease Diagnostic Assistant using Hybrid CNN-Transformer

> Early detection of retinal diseases from fundus images using a Hybrid EfficientNetV2-S + Vision Transformer architecture with Explainable AI.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Overview

Retinal diseases such as **Diabetic Retinopathy**, **Glaucoma**, and **Retinal Detachment** are among the leading causes of blindness worldwide. Early diagnosis is critical but requires experienced ophthalmologists and time-consuming manual examination.

This project presents a **Hybrid CNN-Transformer architecture** that combines the powerful local feature extraction capability of **EfficientNetV2-S** with the global contextual reasoning of a **Vision Transformer Encoder** to accurately classify retinal fundus images into **10 disease categories**.

The model also integrates **Grad-CAM Explainable AI** to visualize disease-specific regions, improving transparency and clinical interpretability. :contentReference[oaicite:1]{index=1}

---

# 📷 Project Architecture

<p align="center">
<img src="Arch_final.jpeg" width="900">
</p>

---

# 🖼 Dataset Samples

## Original Images

<p align="center">
<img src="Sample Images of Original Class.png" width="850">
</p>

## Augmented Images

<p align="center">
<img src="Sample Images of Augmented Class.png" width="850">
</p>

---

# ✨ Features

- Hybrid CNN + Transformer architecture
- EfficientNetV2-S backbone
- Vision Transformer encoder
- Transfer Learning
- Explainable AI using Grad-CAM
- Multi-class retinal disease classification
- Class imbalance handling
- Data augmentation pipeline
- Two-phase transfer learning
- Early stopping & learning-rate scheduling

---

# 🎯 Disease Classes

The model detects **10 retinal diseases**

| Class |
|---------|
| Central Serous Chorioretinopathy |
| Diabetic Retinopathy |
| Disc Edema |
| Glaucoma |
| Healthy Retina |
| Macular Scar |
| Myopia |
| Pterygium |
| Retinal Detachment |
| Retinitis Pigmentosa |

The dataset consists of **21,577 fundus images**, including **5,335 original** and **16,242 augmented** images across the ten classes. :contentReference[oaicite:2]{index=2}

---

# 🏗 Model Architecture

```
Fundus Image
      │
      ▼
Image Preprocessing
      │
      ▼
EfficientNetV2-S Backbone
(Local Feature Extraction)
      │
      ▼
Feature Map (7×7×C)
      │
      ▼
Patch Embedding
      │
      ▼
CLS Token + Positional Encoding
      │
      ▼
Transformer Encoder
(6 Layers)
      │
      ▼
Dense Classification Head
      │
      ▼
Softmax
      │
      ▼
10 Disease Classes
```

The architecture performs feature extraction using EfficientNetV2-S, converts the feature map into transformer tokens, processes them through a lightweight Transformer encoder, and predicts one of ten retinal disease classes. :contentReference[oaicite:3]{index=3}

---

# ⚙️ Data Preprocessing

- Image resizing (224×224)
- CLAHE enhancement
- Image normalization
- Denoising
- Rotation
- Horizontal flip
- Vertical flip
- Random zoom
- Brightness adjustment
- Contrast enhancement
- Oversampling of minority classes

These preprocessing and augmentation steps improve robustness and address class imbalance. :contentReference[oaicite:4]{index=4} :contentReference[oaicite:5]{index=5}

---

# 🧠 Training Strategy

### Phase 1

- Freeze EfficientNet backbone
- Train classifier head

### Phase 2

- Unfreeze backbone
- Fine-tune complete model

Optimization includes:

- AdamW Optimizer
- Learning Rate Scheduling
- Early Stopping
- Dropout
- Weight Decay
- Class Weighted Cross Entropy

:contentReference[oaicite:6]{index=6}

---

# 📊 Performance

| Model | Accuracy | Macro F1 |
|--------|-----------|-----------|
| ResNet50 | 86% | 0.89 |
| DenseNet121 | 88–90% | ~0.89 |
| **EfficientNetV2-S + Transformer** | **93%** | **0.93** |

The proposed hybrid model outperformed the CNN baselines, particularly on minority classes and diseases requiring global contextual understanding. :contentReference[oaicite:7]{index=7}

---

# 📈 Confusion Matrix

<p align="center">
<img src="confusion matrix.png" width="700">
</p>

---

# 🔥 Explainable AI (Grad-CAM)

The model incorporates **Grad-CAM** to highlight image regions that contribute most to the prediction, improving transparency and aiding clinical interpretation.

<p align="center">
<img src="grad cam.png" width="700">
</p>

The Grad-CAM visualizations focus on clinically meaningful retinal regions, supporting trust in the model's predictions. :contentReference[oaicite:8]{index=8}

---

# 🛠 Tech Stack

- Python
- TensorFlow
- PyTorch
- EfficientNetV2-S
- Vision Transformer
- OpenCV
- NumPy
- Pandas
- Scikit-Learn
- Matplotlib
- Grad-CAM

---

# 📂 Repository Structure

```
.
├── Arch_final.jpeg
├── Sample Images of Original Class.png
├── Sample Images of Augmented Class.png
├── confusion matrix.png
├── grad cam.png
├── eye-diseases-detection.ipynb
├── mobilenet-vit.ipynb
├── efficientnet-b0.ipynb
├── densenet-eye-detection2.ipynb
├── Phase1.jpeg.jpg
└── README.md
```

---

# 🚀 Future Improvements

- Vision Transformer Large
- Swin Transformer
- Self-Supervised Pretraining
- ONNX/TensorRT deployment
- Web application using Streamlit
- Mobile deployment
- Clinical validation on external datasets

These directions align with the future work discussed in the project report. :contentReference[oaicite:9]{index=9} :contentReference[oaicite:10]{index=10}

---

# 📚 Citation

If you use this work in your research, please cite:

```
Sri Bhuvana Sankar T,
Multi-Class Early Detection of Retinal Diseases from Fundus Images
using Hybrid CNN Models,
2025.
```

---

# 👨‍💻 Author

**Sri Bhuvana Sankar T**

Computer Science Engineering

Amrita Vishwa Vidyapeetham

Email: sri692004@gmail.com

---

## ⭐ If you found this project useful, consider giving it a star!
