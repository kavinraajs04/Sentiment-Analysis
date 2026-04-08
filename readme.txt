# 🎬 Sentiment Analysis System

A Machine Learning project that classifies movie reviews as **Positive** or **Negative** using Natural Language Processing (NLP) techniques. This project focuses on data preprocessing, feature extraction, model building, and evaluation.

---

## 📌 Project Overview

Understanding user sentiment from text data is an important task in many real-world applications such as product reviews, movie ratings, and feedback analysis.

This project uses Machine Learning to:

* Analyze textual review data
* Extract meaningful features using NLP
* Classify sentiment as Positive or Negative
* Evaluate model performance using standard metrics

---

## 🎯 Objectives

* Build a sentiment classification model using Machine Learning
* Perform text preprocessing and feature extraction
* Achieve good accuracy using TF-IDF and Logistic Regression
* Save the trained model for future predictions

---

## 📊 Dataset Information

* **Dataset Name:** IMDB Movie Reviews Dataset
* **Source:** Kaggle
* **Total Records:** 50,000 reviews
* **Target Variable:** Sentiment (Positive / Negative)

---

## 📁 Features Used

* Review Text (Input feature)

---

## 🧠 Machine Learning Model

### 🔹 Algorithm Used

* Logistic Regression

### 🔹 Why Logistic Regression?

* Efficient for text classification problems
* Performs well with TF-IDF features
* Simple and interpretable model

---

## ⚙️ Project Workflow

1. Data Collection

2. Data Preprocessing

   * Removing HTML tags
   * Removing special characters
   * Converting text to lowercase

3. Feature Extraction

   * TF-IDF Vectorization

4. Train-Test Split (80:20)

5. Model Training

6. Model Evaluation

7. Model Saving using Pickle

---

## 📈 Evaluation Metrics

* Accuracy Score
* Confusion Matrix
* Precision, Recall, F1-Score

---

## 💻 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Pickle

---

## 📁 Project Structure

```
Sentiment_Analysis_Project/
│
├── data/
│   └── IMDB Dataset.csv
│
├── notebook/
│   └── sentiment_analysis.ipynb
│
├── model/
│   ├── sentiment_model.pkl
│   └── tfidf_vectorizer.pkl
│
└── README.md
```

---

## ▶️ How to Run the Project

### Step 1: Install Dependencies

```
python -m pip install pandas numpy scikit-learn
```

### Step 2: Open Notebook

```
notebook/sentiment_analysis.ipynb
```

### Step 3: Run All Cells

* Load dataset
* Preprocess text
* Train model
* Evaluate performance

### Step 4: Model Files Generated

* `sentiment_model.pkl`
* `tfidf_vectorizer.pkl`

---

## 📊 Sample Output

**Input Review:**
"This movie was absolutely amazing and fantastic!"

**Predicted Sentiment:**
Positive

---

## 🔍 Key Insights

* Text preprocessing significantly improves model accuracy
* TF-IDF effectively converts text into numerical features
* Logistic Regression performs well for binary classification tasks

---

## 🚀 Future Enhancements

* Improve model using deep learning (LSTM, BERT)
* Add support for multi-class sentiment (Neutral)
* Integrate with real-time applications
* Perform advanced text visualization

---

## 👨‍💻 Author

**Kavin Raaj S**

---

## ⭐ Conclusion

This project demonstrates how Machine Learning and NLP techniques can be used to classify textual data effectively and generate meaningful insights from user reviews.


Dataset Link:-https://tinyurl.com/datasetmltp
