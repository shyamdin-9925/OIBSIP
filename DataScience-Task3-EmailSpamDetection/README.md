<p align="center">
  <img src="assets/banner.png" alt="Email Spam Detection Banner" width="100%">
</p>

<h1 align="center">📧 Email Spam Detection using Machine Learning</h1>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?style=for-the-badge&logo=pandas)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge&logo=scikitlearn)
![License](https://img.shields.io/badge/License-MIT-red?style=for-the-badge)

</p>

---

# 📌 Project Overview

This project was developed as part of the **Oasis Infobyte Data Science Internship**.

The objective of this project is to **classify SMS messages as Spam or Ham (Not Spam)** using Machine Learning and Natural Language Processing (NLP).

The project demonstrates the complete Machine Learning workflow:

- 📥 Data Loading
- 🧹 Data Cleaning
- 🔍 Exploratory Data Analysis (EDA)
- 📝 Text Preprocessing
- 🔤 TF-IDF Vectorization
- 🤖 Model Training
- 📊 Model Evaluation
- 📧 Spam Prediction

---

# 📂 Dataset

The project uses the **SMS Spam Collection Dataset**.

| Property | Value |
|----------|-------|
| Total Records | 5572 |
| Classes | 2 |
| Input | SMS Messages |
| Output | Spam / Ham |

### Input Feature

- SMS Message

### Target Variable

- Spam
- Ham

---

# 🛠 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib
- Jupyter Notebook

---

# 📊 Exploratory Data Analysis

The following analysis was performed:

- ✅ Dataset Inspection
- ✅ Missing Value Analysis
- ✅ Duplicate Removal
- ✅ Spam vs Ham Distribution
- ✅ Pie Chart
- ✅ Count Plot
- ✅ Message Length Analysis
- ✅ Histogram
- ✅ Box Plot
- ✅ Correlation Heatmap
- ✅ Top Frequent Words

---

# 🧠 Natural Language Processing (NLP)

The following preprocessing techniques were applied:

- Lowercase Conversion
- Stopword Removal
- TF-IDF Vectorization

---

# 🤖 Machine Learning Model

## Multinomial Naive Bayes

The model was trained using the **Multinomial Naive Bayes** algorithm for text classification.

---

# 📈 Model Performance

| Metric | Score |
|---------|-------|
| Accuracy  |:  0.9651 (96.51%) |
| Precision |:  1.0000 (100.00%)|
| Recall    |:  0.7517 (75.17%) |
| F1 Score  |:  0.8583 (85.83%) |

### 📌 Conclusion

The trained model successfully classifies SMS messages into **Spam** and **Ham** with high accuracy.

---

# 📸 Project Output

The notebook generates the following outputs:

- Dataset Preview
- Spam vs Ham Count Plot
- Pie Chart
- Message Length Histogram
- Box Plot
- Correlation Heatmap
- Confusion Matrix
- Classification Report
- Spam Prediction
- Ham Prediction

---

# 📁 Project Structure

```text
DataScience-Task3-EmailSpamDetection/
│
├── dataset/
│   └── spam.csv
│
├── notebook/
│   └── Email_Spam_Detection.ipynb
│
├── model/
│   ├── spam_model.pkl
│   └── vectorizer.pkl
│
├── screenshots/
│   ├── dataset_preview.png
│   ├── countplot.png
│   ├── pie_chart.png
│   ├── histogram.png
│   ├── boxplot.png
│   ├── heatmap.png
│   ├── confusion_matrix.png
│   ├── classification_report.png
│   ├── spam_prediction.png
│   └── ham_prediction.png
│
├── assets/
│   └── banner.png
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

# 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/shyamdin-9925/OIBSIP.git
```

Move to the project folder:

```bash
cd OIBSIP/DataScience-Task3-EmailSpamDetection
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

# 📋 Requirements

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
joblib
jupyter
```

---

# 🎯 Results

- Successfully analyzed the SMS Spam dataset.
- Removed missing and duplicate records.
- Performed text preprocessing using NLP.
- Converted text into numerical features using TF-IDF.
- Trained the Multinomial Naive Bayes model.
- Successfully classified SMS messages as Spam or Ham.
- Saved the trained model and vectorizer.

---

# 📚 Learning Outcomes

Through this project I learned:

- Natural Language Processing (NLP)
- Text Cleaning
- Stopword Removal
- TF-IDF Vectorization
- Spam Detection
- Multinomial Naive Bayes
- Text Classification
- Model Evaluation
- Confusion Matrix
- Classification Report

---

# 👨‍💻 Author

**Shyamdin Prajapati**

**Data Science Intern**  
Oasis Infobyte

### 🌐 Connect with Me

- **GitHub:** https://github.com/shyamdin-9925
- **LinkedIn:** https://www.linkedin.com/in/shyamdin-prajapati-41bbb62b5

---

<div align="center">

### ⭐ If you found this project helpful, please consider giving it a Star!

**Thank you for visiting! 😊**

</div>