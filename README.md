# 🩺 AI-Powered Retinal Disease Diagnostic Assistant with Vision Transformer

An AI-powered medical imaging system for **early detection of retinal diseases** from fundus images using a **Hybrid CNN-Transformer architecture**. The project combines the strong local feature extraction capabilities of **EfficientNetV2-S** with the global contextual learning of **Vision Transformers (ViT)** to accurately classify retinal diseases.

---

## 📌 Overview

Retinal diseases are among the leading causes of blindness worldwide. Early diagnosis is critical for preventing permanent vision loss.

This project proposes a **Hybrid CNN-Transformer model** that performs **multi-class retinal disease classification** using retinal fundus images. The model was trained on over **21,000 augmented retinal images** and demonstrates superior performance compared to traditional CNN architectures such as ResNet50 and DenseNet121. :contentReference[oaicite:0]{index=0}

---

## 🚀 Features

- Hybrid EfficientNetV2-S + Vision Transformer architecture
- Multi-class retinal disease classification
- Detects **10 retinal diseases**
- Automated preprocessing pipeline
- Data augmentation and class balancing
- Two-phase transfer learning strategy
- Explainable AI using Grad-CAM
- Performance comparison with ResNet50 and DenseNet121

---

## 🧠 Diseases Detected

The model classifies the following retinal conditions:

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

These ten disease categories are used throughout the training and evaluation process. :contentReference[oaicite:1]{index=1}

---

## 🏗️ Model Architecture

The proposed architecture consists of:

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
Patch Embedding
      │
      ▼
Transformer Encoder
(Global Context Learning)
      │
      ▼
Classification Head
      │
      ▼
10 Disease Predictions
```

The hybrid model extracts local retinal features using EfficientNetV2-S and models long-range dependencies using a lightweight Transformer encoder. :contentReference[oaicite:2]{index=2}

---

## 📊 Dataset

**Dataset**

Eye Disease Image Dataset (Mendeley)

**Total Images**

- Original Images: **5,335**
- Augmented Images: **16,242**
- Total Images: **21,577**

**Train / Validation / Test Split**

- Training: 70%
- Validation: 15%
- Testing: 15%

The dataset was balanced using targeted augmentation and oversampling techniques. :contentReference[oaicite:3]{index=3}

---

## 🔄 Data Preprocessing

The preprocessing pipeline includes:

- Image resizing (224×224)
- Normalization
- CLAHE (Contrast Limited Adaptive Histogram Equalization)
- Denoising filters
- Random rotations
- Horizontal & vertical flips
- Zoom augmentation
- Brightness & contrast adjustment
- Oversampling of minority classes

---

## 🛠️ Technologies Used

- Python
- TensorFlow / PyTorch
- EfficientNetV2-S
- Vision Transformer (ViT)
- OpenCV
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Grad-CAM

---

## 📁 Repository Structure

```
.
├── Arch_final.jpeg
├── Phase1.jpeg.jpg
├── densenet-eye-detection2.ipynb
├── efficientnet-b0.ipynb
├── eye-diseases-detection.ipynb
├── mobilenet-vit.ipynb
└── README.md
```

---

## 📈 Results

| Model | Accuracy | Macro F1 |
|---------|-----------|-----------|
| ResNet50 | 86% | 0.89 |
| DenseNet121 | 88–90% | ~0.89 |
| **EfficientNetV2-S + Transformer** | **93%** | **0.93** |

The Hybrid CNN-Transformer model achieved the best overall performance, outperforming conventional CNN architectures in both accuracy and macro F1-score. :contentReference[oaicite:4]{index=4}

---

## 📷 Explainable AI

To improve model transparency, **Grad-CAM** was used to generate attention heatmaps highlighting retinal regions responsible for disease prediction.

This allows clinicians to better understand and validate model decisions. :contentReference[oaicite:5]{index=5}

---

## ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/AI-Powered-Retinal-Disease-Diagnostic-Assistant-with-Vision-Transformer.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Open Notebook

Run any of the notebooks:

```
eye-diseases-detection.ipynb
```

or

```
mobilenet-vit.ipynb
```

using Jupyter Notebook or Google Colab.

---

## 📌 Future Improvements

- Real-time web application
- Clinical deployment
- Mobile screening application
- Self-supervised pretraining
- External validation on diverse datasets
- ONNX/TensorRT optimization for faster inference

---

## 👨‍💻 Authors

**Sri Bhuvana Sankar T**

Computer Science & Engineering

Amrita Vishwa Vidyapeetham

---

## 📄 Citation

If you use this work in your research, please cite:

> Sri Bhuvana Sankar T et al.
> **Multi-Class Early Detection of Retinal Diseases from Fundus Images using Hybrid CNN Models**

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
