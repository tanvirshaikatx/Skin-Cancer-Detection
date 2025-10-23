# 🩺 Skin Cancer Detection using CNN and Transfer Learning

## 📘 Overview
This project aims to detect **skin cancer (malignant vs benign)** using **deep learning** models. The task involves classifying dermoscopic images into benign and malignant classes and comparing different CNN-based architectures, including a custom CNN and several transfer learning models.

---

## 📂 Dataset
- **Source:** [Kaggle - Skin Cancer (Malignant vs Benign)](https://www.kaggle.com/datasets/fanconic/skin-cancer-malignant-vs-benign?resource=download)  
- **Classes:** 2 (Benign, Malignant)  
- **Format:** JPEG images (~3,600 total)  
- **Description:** Labeled dermoscopic images for binary classification.

---

## 🧠 Models Implemented
| Model | Description |
|--------|-------------|
| **Simple CNN** | Custom CNN with convolutional, pooling, and dense layers trained from scratch. |
| **EfficientNetB0** | Transfer learning model with frozen ImageNet weights. |
| **ResNet50** | Transfer learning model with frozen base layers. |
| **VGG16** | Transfer learning model with frozen convolutional base and new classifier head. |

---

## ⚙️ Implementation Details
- **Frameworks:** TensorFlow / Keras  
- **Language:** Python  
- **Libraries:**
  ```bash
  pip install numpy pandas matplotlib pillow scikit-learn opencv-python tensorflow keras

## 📊 Model Performance Summary

| Model | Test Accuracy |
|--------|----------------|
| **Simple CNN** | **83.33%** |
| **EfficientNetB0** | 54.55% |
| **ResNet50** | 55.15% |
| **VGG16** | 75.30% |

---

## 🧩 Detailed Model Comparison

### 1️⃣ Simple CNN
- **Architecture:** Custom-built CNN with convolutional, pooling, and dense layers.  
- **Result:** Achieved the **highest test accuracy (83.33%)** among all models.  
- **Reasoning:** The model learned features directly from the skin lesion dataset, allowing it to effectively adapt to domain-specific patterns and characteristics.

---

### 2️⃣ Transfer Learning Models

| Model | Accuracy | Notes |
|--------|-----------|-------|
| **EfficientNetB0** | 54.55% | Underperformed due to frozen base and domain shift. |
| **ResNet50** | 55.15% | Similar issues; pre-trained features not optimal for medical images. |
| **VGG16** | 75.30% | Performed better among transfer models but still below the custom CNN. |

---

### 💡 Key Insight
Transfer learning models performed worse primarily due to **domain shift** (trained on ImageNet, not medical images) and **frozen base layers**, which limited their ability to learn task-specific features. In contrast, the **Simple CNN** learned directly from the dataset, making it more adaptable and effective for skin cancer classification.

🧩 Analysis & Discussion

Simple CNN achieved the best accuracy (83.33%), proving effective for this dataset.

Transfer Learning models (EfficientNetB0, ResNet50, VGG16) underperformed due to:

Domain Shift: Pre-trained on ImageNet (general objects), not medical images.

Frozen Layers: Prevented learning domain-specific features.

Limited Data: Complex models require larger datasets.

The Simple CNN learned relevant features directly from the data, making it more adaptable and efficient for this specific medical task.

🚀 Future Work

Fine-tune upper layers of transfer models for domain adaptation.

Increase dataset size and apply stronger augmentation.

Hyperparameter tuning using Keras Tuner or Optuna.

Add explainability (Grad-CAM or LIME visualization).

Deploy as a web app using Streamlit or Flask.

🧾 Conclusion

The Simple CNN achieved 83.33% accuracy, outperforming pre-trained models like VGG16 (75.30%), ResNet50 (55.15%), and EfficientNetB0 (54.55%).
This demonstrates that a well-designed custom CNN can outperform transfer learning models when applied to domain-specific medical datasets.
With fine-tuning and more data, transfer models could achieve higher accuracy in future work.
