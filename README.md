# CNN_Project
# Traffic Sign Classification using CNN and ResNet

This project implements an end-to-end **traffic sign image classification system** using deep learning.  
It starts from a **scratch-built CNN**, explores model tuning, and finally transitions to **ResNet-based transfer learning** to overcome representation limitations.

---

## 📌 Project Overview

Traffic sign recognition is a critical component of autonomous driving and driver-assistance systems.  
This project explores:

- CNNs trained from scratch
- Model tuning (depth, dropout, learning rate, early stopping)
- Limitations of shallow representations
- Transfer learning using **ResNet50**
- OpenCV-based preprocessing for real-world inference

---

## 🧠 Learning Journey

### 1️⃣ Baseline CNN (from scratch)
- Input size: 32×32
- Multiple convolution blocks
- Achieved ~48% accuracy

### 2️⃣ CNN Tuning
- Added more convolution layers
- Batch normalization
- Dropout regularization
- Learning rate tuning
- Early stopping

📈 Improved accuracy to ~64%

### 3️⃣ Limitation Identified
- Model became **representation-limited**
- Small input size and no prior visual knowledge

### 4️⃣ Transfer Learning (ResNet50)
- Pretrained on ImageNet
- Frozen feature extractor
- Custom classification head
- Data augmentation

🚀 Achieved **~83% test accuracy**

### 5️⃣ OpenCV for Inference
- Used OpenCV for real-world image preprocessing
- Ensures consistent input during prediction

---

## 📊 Dataset

- **GTSRB – German Traffic Sign Recognition Benchmark**
- 43 traffic sign classes
- Kaggle dataset

Dataset is **not included** in the repository due to size.

---

## 🧪 Evaluation Metrics

- Accuracy
- Precision (weighted)
- Recall (weighted)
- F1 Score
- Confusion Matrix

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib / Seaborn
- Scikit-learn
- Google Colab

---

## 📁 Repository Structure

- `notebooks/` → Step-by-step experimentation
- `src/` → Modular Python code
- `models/` → Saved trained models
- `data/` → Dataset instructions
- `requirements.txt` → Dependencies

---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies
3. Download GTSRB dataset
4. Run notebooks in order

---

## 🎯 Key Takeaways

- CNN tuning improves performance incrementally
- Transfer learning dramatically improves generalization
- OpenCV is best used during inference, not training
- Proper evaluation is critical for real-world readiness

---
# Traffic Sign Classification

This project classifies traffic signs using CNN and ResNet.

## Dataset
- [GTSRB Dataset (Kaggle)](https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign)

## Notebooks
- [Scratch CNN](notebooks/02_scratch_cnn_model.ipynb)
- [ResNet Transfer Learning](notebooks/04_resnet_transfer_learning.ipynb)

## Demo
- [Run on Google Colab](https://colab.research.google.com/drive/...)


## 📌 Author

**Manoj**  
Deep Learning | Computer Vision | CNNs | Transfer Learning
