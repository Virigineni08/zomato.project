# 🍽️ Zomato Review Intelligence Dashboard

## 📌 Project Overview

The **Zomato Review Intelligence Dashboard** is an end-to-end Machine Learning and Natural Language Processing (NLP) web application developed using **Python** and **Streamlit**. The application analyzes restaurant reviews, predicts customer sentiment, explores restaurant clusters, and presents business insights through an interactive analytics dashboard.

This project demonstrates the complete Machine Learning workflow, including data preprocessing, feature extraction, model building, clustering, visualization, and deployment.

---

## 🚀 Features

### 📝 Sentiment Analysis

* Predicts customer review sentiment (Positive, Negative, or Neutral)
* Uses TF-IDF Vectorization for text feature extraction
* Implements a Multinomial Naive Bayes classifier
* Displays prediction confidence scores
* Shows review word count
* Visualizes class probabilities

### 📋 Prediction History

* Stores recent predictions during the session
* Download prediction history as a CSV file
* Clear prediction history with one click

### 🏪 Restaurant Explorer

* Explore restaurants based on clustering
* Search restaurants by name
* View average rating, sentiment, cost, and restaurant count
* Compare restaurant clusters

### 📊 Analytics Dashboard

* Interactive cluster distribution (Donut Chart)
* Restaurant rating distribution
* Cost distribution analysis
* Restaurant ranking (Highest Rated, Lowest Cost, Most Popular)

---

## 🛠️ Technologies Used

* Python
* Streamlit
* Pandas
* NumPy
* Scikit-learn
* Plotly
* Pickle
* Regular Expressions (Regex)

---

## 🤖 Machine Learning Models

### Sentiment Analysis

* Multinomial Naive Bayes
* TF-IDF Vectorizer

### Restaurant Segmentation

* K-Means Clustering

---

## 📂 Project Structure

```text
Zomato-Review-Intelligence/
│
├── app.py
├── sentiment_model.pkl
├── tfidf_vectorizer.pkl
├── kmeans_model.pkl
├── scaler.pkl
├── restaurant_clusters.csv
├── requirements.txt
├── README.md
│
└── assets/
    └── zomato_logo.png
```

---

## ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/zomato-review-intelligence-dashboard.git
```

Move into the project folder:

```bash
cd zomato-review-intelligence-dashboard
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

---

## 📈 Application Highlights

* Professional Streamlit User Interface
* Interactive Analytics Dashboard
* Restaurant Search Functionality
* Prediction History Management
* CSV Export Feature
* Responsive Layout
* Business Intelligence Visualizations

---

## 🎯 Future Improvements

* Restaurant Recommendation System
* Deep Learning-based Sentiment Analysis
* User Authentication
* Cloud Database Integration
* Live Restaurant Review Analysis
* Advanced Business Analytics

---

## 👨‍💻 Developer

**Virigineni Chaitanya**

Computer Science and Engineering (Artificial Intelligence & Machine Learning)

---

## 📜 License

This project is developed for educational and learning purposes.
