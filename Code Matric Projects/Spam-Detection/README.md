# 📩 SMS Spam Detection using Machine Learning

## 📌 Project Overview

This project builds a Machine Learning model to classify SMS messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP) techniques.

The text messages are preprocessed, converted into numerical features using **TF-IDF Vectorization**, and classified using the **Multinomial Naive Bayes** algorithm.

---

## 🚀 Features

- Load and analyze SMS Spam Collection dataset
- Perform Exploratory Data Analysis (EDA)
- Text preprocessing
  - Convert text to lowercase
  - Remove punctuation
  - Remove numbers
  - Remove stopwords
  - Apply stemming
- Convert text into TF-IDF features
- Train a Naive Bayes classifier
- Evaluate the model
- Visualize results using a Confusion Matrix
- Predict whether a new SMS is Spam or Ham

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- WordCloud

---

## 📂 Project Structure

```text
SMS-Spam-Classification/
│
├── spam.csv
├── spam_detection.ipynb
├── README.md
└── requirements.txt
```

---

## 📊 Machine Learning Workflow

1. Load Dataset
2. Perform EDA
3. Clean and preprocess text
4. TF-IDF Vectorization
5. Train/Test Split
6. Train Multinomial Naive Bayes Model
7. Evaluate Model
8. Predict New SMS Messages

---

## 📈 Model Performance

Evaluation Metrics:

- Accuracy Score
- Classification Report
- Confusion Matrix

Expected Accuracy: **97%–99%**

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/SMS-Spam-Classification.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `spam_detection.ipynb` and run all cells.

---

## 📷 Output

The project generates:

- Class Distribution Plot
- Message Length Distribution
- Ham Word Cloud
- Spam Word Cloud
- Confusion Matrix
- Spam/Ham Prediction for custom messages

---

## 📚 Dataset

SMS Spam Collection Dataset

---

## 👨‍💻 Author

**Shoaib Alam**

Software Engineering Student

Interested in:
- Artificial Intelligence
- Machine Learning
- AI Automation
- Python Development