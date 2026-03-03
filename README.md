# Flipkart_statement-
# 🛍️ Flipkart Sentiment Analysis Web App

A Machine Learning based web application that predicts whether a Flipkart product review is **Positive** or **Negative** using Natural Language Processing (NLP) and Flask.

---

## 🚀 Project Overview

This project analyzes customer reviews and classifies them into:

* ✅ Positive Sentiment
* ❌ Negative Sentiment

The application is built using:

* Python
* Flask
* Scikit-learn
* Pandas
* HTML/CSS

---

## 🧠 Machine Learning Model

The model is trained using:

* Text Preprocessing (Cleaning, Lowercasing, Removing Stopwords)
* TF-IDF Vectorization
* Logistic Regression / Naive Bayes (or your model name)

---

## 📂 Project Structure

```
flipkart_sentiment_analysis/
│
├── app.py
├── model.pkl
├── vectorizer.pkl
├── requirements.txt
├── templates/
│     └── index.html
├── static/
│     └── style.css
└── README.md
```

---

## ⚙️ Installation (Local Setup)

### 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/flipkart_sentiment_analysis.git
cd flipkart_sentiment_analysis
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate:

* Windows:

```bash
venv\Scripts\activate
```

* Linux/Mac:

```bash
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run Application

```bash
python app.py
```

Open browser:

```
http://127.0.0.1:5000
```

---

## 🌍 Deployment (AWS EC2)

1. Launch Ubuntu EC2 instance
2. Install Python & pip
3. Clone project
4. Install requirements
5. Run:

```python
app.run(host="0.0.0.0", port=5000)
```

Access via:

```
http://YOUR_PUBLIC_IP:5000
```

---

## 📸 Features

* User-friendly interface
* Real-time sentiment prediction
* Machine Learning powered
* Deployable on cloud

---

## 🎯 Future Improvements

* Add database to store reviews
* Add user authentication
* Deploy using Gunicorn & Nginx
* Improve UI design

---

## 👩‍💻 Author

Vaibhavi Tayade
Python Developer | Data Analyst

---

⭐ If you like this project, give it a star on GitHub!
