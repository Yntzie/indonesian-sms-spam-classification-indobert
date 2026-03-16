# Indonesian SMS Spam Classification using IndoBERT

This project implements a **machine learning model for detecting spam SMS messages in Indonesian language** using **IndoBERT fine-tuning**.

The model is trained on an Indonesian SMS Spam dataset and fine-tuned using the HuggingFace Transformers library.

## 📌 Project Overview

Spam SMS messages are a common issue in digital communication.  
This project aims to build a **text classification model** that can automatically classify SMS messages into:

- **Spam**
- **Ham (Not Spam)**

The project uses a **pretrained language model (IndoBERT)** which is fine-tuned on the SMS dataset to improve classification performance.

---

## 📊 Dataset

Dataset used:

**Indonesian SMS Spam Dataset**

Source:
https://www.kaggle.com/datasets/gevabriel/indonesian-sms-spam

Dataset contains:
- SMS text messages
- Label (spam / ham)

Example:

| SMS | Label |
|----|----|
| Selamat! Anda memenangkan hadiah | spam |
| Besok kita meeting jam 10 | ham |

---

## 🧠 Model

The model used in this project:

**IndoBERT Base**

Pretrained model:
**indobenchmark/indobert-base-p1**

The model is fine-tuned using HuggingFace `transformers`.

Architecture:
IndoBERT → Classification Head → Spam / Ham
---

## ⚙️ Technologies Used

- Python
- PyTorch
- HuggingFace Transformers
- Scikit-learn
- Pandas
- Matplotlib
- Seaborn
- NLTK

---

## 🚀 Training Process

Steps performed in this project:

1. Load dataset
2. Data preprocessing
3. Train-test split
4. Tokenization using IndoBERT tokenizer
5. Fine-tuning IndoBERT
6. Model evaluation

---

## 📈 Model Performance

Evaluation results:

| Metric | Score |
|------|------|
| Accuracy | **97%** |
| Precision | 0.97 |
| Recall | 0.97 |
| F1-score | 0.97 |

Classification Report:

---

## 🧪 How to Run

### 1️⃣ Clone repository

```bash
git clone https://github.com/Yntzie/indonesian-sms-spam-classification-indobert.git

```bash
HTTPS
git clone git@github.com:Yntzie/indonesian-sms-spam-classification-indobert.git

or SSH
git clone git@github.com:Yntzie/indonesian-sms-spam-classification-indobert.git

pip install -r requirements.txt