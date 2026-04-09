# emailSpamDetection
# 📧 Spam Email Detection System

This project focuses on building an intelligent **Spam Email Detection System** using multiple Machine Learning approaches and comparing their performance.

## 🚀 Models Implemented

1. **Naive Bayes + TF-IDF**

   * Converts text into numerical features using TF-IDF
   * Uses probabilistic classification for spam detection

2. **Logistic Regression + TF-IDF**

   * Applies linear classification on TF-IDF features
   * Provides better generalization compared to Naive Bayes

3. **Logistic Regression + Word2Vec**

   * Uses Word2Vec embeddings to capture semantic meaning of words
   * Converts sentences into dense vectors and performs classification

---

## 🧠 Key Concepts Used

* Text Preprocessing (tokenization, cleaning)
* Feature Extraction (TF-IDF, Word2Vec)
* Machine Learning Models (Naive Bayes, Logistic Regression)
* Model Evaluation (Accuracy, Classification Report)

---

## 📊 Results

* Compared performance of all three models
* Observed that:

  * TF-IDF works well for traditional models
  * Word2Vec captures deeper semantic meaning
* Achieved high accuracy on spam classification

---

## 🛠️ Tech Stack

* Python 🐍
* Scikit-learn
* Gensim (Word2Vec)
* Pandas, NumPy

---

## 🎯 Use Case

* Email spam filtering
* Text classification tasks
* NLP learning project for beginners

---

## 💡 Future Improvements

* Use FastText for better handling of unknown words
* Apply Deep Learning models (LSTM, BERT)
* Deploy as API using FastAPI

---

## 🙌 Conclusion

This project demonstrates how different **text representation techniques** (TF-IDF vs Word2Vec) impact model performance in spam detection tasks.
