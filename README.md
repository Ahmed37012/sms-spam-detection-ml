# 📩 SMS Spam Detection using Machine Learning

## 📌 Project Overview
This project aims to build a machine learning model capable of detecting spam SMS messages using Natural Language Processing (NLP) techniques.

The dataset contains labeled SMS messages classified as **spam** or **ham** (legitimate messages).

---

## 🧠 Techniques Used
- Text preprocessing
- TF-IDF Vectorization
- N-grams (unigrams and bigrams)
- Logistic Regression
- Naive Bayes (comparison)
- Pipeline to prevent data leakage
- Confusion Matrix & Classification Report

---

## 📂 Dataset
- **Name:** SMS Spam Collection
- **Source:** Kaggle
- **Classes:** Spam / Ham

---

## ⚙️ Model Pipeline
```text
Raw Text
   ↓
TF-IDF Vectorization (n-grams)
   ↓
Logistic Regression Classifier
A pipeline was used to ensure clean training and avoid data leakage.

📊 Evaluation Metrics
Accuracy

Precision

Recall

F1-score

Confusion Matrix

Results (Logistic Regression)
Accuracy: ~96%

Precision (Spam): 100%

Recall (Spam): ~76%

🔍 Model Comparison
Model	Accuracy
Logistic Regression	~96.4%
Naive Bayes	~96.8%

Although Naive Bayes achieved slightly higher accuracy, Logistic Regression was preferred due to fewer false positives.

🧪 Example Predictions
text
Copier le code
Message: "Congratulations! You have won a free ticket"
Prediction: HAM

Message: "Hey, are we meeting tomorrow?"
Prediction: HAM
🚀 How to Run
Open the notebook in Google Colab

Upload the dataset (spam.csv)

Run all cells sequentially

📌 Conclusion
The model demonstrates strong performance in detecting spam messages while minimizing false positives, making it suitable for real-world spam filtering systems.

👨‍💻 Author
Ahmed Baccari
2nd Year Computer Engineering Student