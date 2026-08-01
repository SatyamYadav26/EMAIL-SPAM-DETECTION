# 📧 Email Spam Detection using Naive Bayes

## 📌 Project Overview

This project implements an **Email/SMS Spam Detection System** using **Machine Learning** and **Natural Language Processing (NLP)** techniques. It classifies messages as **Spam** or **Ham (Legitimate)** by applying **TF-IDF Vectorization** and a **Multinomial Naive Bayes** classifier. The system also allows users to enter custom messages for real-time spam prediction.

---

## 🎯 Objectives

- Load and preprocess a labeled spam dataset.
- Clean and normalize text data.
- Convert text into numerical features using TF-IDF.
- Train a Multinomial Naive Bayes classifier.
- Evaluate model performance using standard metrics.
- Predict whether a user-entered message is Spam or Ham.

---

## 📂 Dataset

This project uses the **SMS Spam Collection Dataset** (`spam.csv`).

### Dataset Columns

| Column | Description |
|---------|-------------|
| `v1` | Label (`ham` or `spam`) |
| `v2` | Message Text |

The unused columns (`Unnamed: 2`, `Unnamed: 3`, and `Unnamed: 4`) are removed during preprocessing.

---

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Regular Expressions (re)
- TF-IDF Vectorizer
- Multinomial Naive Bayes

---

## ⚙️ Project Workflow

1. Load the dataset.
2. Remove unnecessary columns.
3. Clean and preprocess the text.
4. Split the dataset into training and testing sets.
5. Convert text into TF-IDF feature vectors.
6. Train the Naive Bayes classifier.
7. Evaluate the model using accuracy, confusion matrix, and classification report.
8. Predict Spam or Ham for user-entered messages.

---

## 📊 Model Evaluation

The model is evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

**Expected Accuracy:** **97% – 99%** (depending on train-test split)

---

## 📁 Project Structure

```text
Email-Spam-Detection/
│── spam.csv
│── spam_detector.py
│── README.md
│── requirements.txt
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Email-Spam-Detection.git
```

### 2. Navigate to the Project Folder

```bash
cd Email-Spam-Detection
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install pandas scikit-learn
```

---

## ▶️ Run the Project

```bash
python spam_detector.py
```

---

## 💻 Sample Output

```
===================================
      SPAM DETECTOR
===================================

Enter Email/SMS:

Congratulations! You have won a FREE iPhone.
Click here to claim your reward.

Prediction : SPAM
Confidence : 99.24%

⚠ Warning! This message is likely SPAM.
```

### Another Example

```
Enter Email/SMS:

Hey, are we meeting tomorrow at 10 AM?

Prediction : HAM
Confidence : 99.87%

✅ This message appears SAFE.
```

---

## ✨ Features

- Text preprocessing and cleaning
- TF-IDF feature extraction
- Multinomial Naive Bayes classifier
- High prediction accuracy
- Interactive user input
- Real-time spam detection
- Prediction confidence score

---

## 📦 Requirements

```
Python 3.x
pandas
scikit-learn
```

---

## 🔮 Future Enhancements

- Streamlit Web Application
- Flask API Integration
- Email Attachment Analysis
- Deep Learning Models (LSTM/BERT)
- Multi-language Spam Detection
- Spam Keyword Highlighting
- Phishing Email Detection

---


## ⭐ Support

If you found this project helpful, please consider giving it a **⭐ Star** on GitHub!
