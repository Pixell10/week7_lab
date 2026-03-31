# week7_lab
lab 7 
# 🧠 CNN Image Classification (MNIST)

## 📌 Project Overview
This project implements a Convolutional Neural Network (CNN) using PyTorch to classify handwritten digits from the MNIST dataset.

The goal is to:
- Build a baseline CNN model
- Train and evaluate performance
- Analyze model behavior
- Experiment with improvements like:
  - Learning rate tuning
  - Dropout regularization
  - L2 regularization (weight decay)
  - Data augmentation
  - Deeper architectures

---

## ⚙️ Tech Stack
- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib / Seaborn
- Scikit-learn

---

## 📂 Dataset
- Dataset: MNIST
- Training samples: 60,000
- Test samples: 10,000
- Image size: 28×28 (grayscale)

### Preprocessing:
- Converted to tensor
- Normalized using:
  - Mean: 0.1307
  - Std: 0.3081

---

## 🏗 Model Architecture (Baseline CNN)

Input (1 × 28 × 28)

→ Conv2d (1 → 32) + ReLU + MaxPool  
→ Conv2d (32 → 64) + ReLU + MaxPool  
→ Conv2d (64 → 128) + ReLU + MaxPool  

→ Flatten  

→ Fully Connected (1152 → 256) + ReLU  
→ Fully Connected (256 → 10)  

Output: 10 classes (digits 0–9)

---

## 🚀 Training Setup

| Parameter        | Value        |
|----------------|-------------|
| Optimizer       | Adam        |
| Learning Rate   | 0.001       |
| Epochs          | 5           |
| Batch Size      | 64          |
| Loss Function   | CrossEntropyLoss |
| Device          | CPU / CUDA  |

---

## 📊 Results

- Model successfully learns digit classification
- Accuracy improves over epochs
- Confusion matrix used for evaluation

### Evaluation Metrics:
- Training Loss
- Test Loss
- Accuracy
- Confusion Matrix

---

## 📉 Experiments & Tasks

### ✅ Task 1 — Hyperparameter Tuning
- Compared different learning rates, batch sizes, and optimizers

---

### ✅ Task 2 — Dropout Regularization
- Added nn.Dropout(p)
- Tested p = 0.25 and p = 0.5

Result:
- Training accuracy decreases
- Test generalization improves

---

### ✅ Task 3 — L2 Regularization (Weight Decay)

Adam(weight_decay = 1e-4 or 5e-4)

Result:
- Helps control model complexity
- Slight improvement in test loss

---

### ✅ Task 4 — Data Augmentation
- Random Rotation
- Horizontal Flip

---

### ✅ Task 5 — Deeper CNN
- Increased number of convolution layers
- Compared performance

---

## 📈 Visualization

- Loss vs Epoch
- Accuracy vs Epoch
- Confusion Matrix heatmap

---

## 🔁 Reproducibility

Random seeds are fixed for:
- Python
- NumPy
- PyTorch

---

## 🧪 Key Learnings

- CNNs are effective for image classification
- Overfitting handled using dropout and weight decay
- Learning rate is critical
- Deeper models require proper tuning

---

## ▶️ How to Run

pip install torch torchvision torchaudio matplotlib seaborn scikit-learn

jupyter notebook CNN_Image_Classification.ipynb

---

## 📌 Future Improvements
- GPU training
- Batch Normalization
- ResNet architecture
- Hyperparameter optimization

---

## 👤 Author
Steve
