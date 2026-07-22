# 🧠 AI-Based Mental Health Analysis using NLP

## 📌 Overview

AI-Based Mental Health Analysis is a Natural Language Processing (NLP) project that analyzes a user's text to identify their emotional state and overall sentiment. The application classifies text into one of five emotions—**Happy, Sad, Anxiety, Stress,** or **Neutral**—and provides supportive wellness suggestions based on the prediction.

This project combines text preprocessing, TF-IDF vectorization, and Machine Learning techniques to build a fast and lightweight mental wellness analysis system with a user-friendly Flask web interface.

> **Disclaimer:** This application is designed for educational purposes and general wellness support only. It is **not** intended to diagnose mental health conditions or replace professional medical advice.

---

# ✨ Features

* 🧠 Emotion Detection

  * Happy
  * Sad
  * Anxiety
  * Stress
  * Neutral

* 😊 Sentiment Analysis

  * Positive
  * Negative
  * Neutral

* 📝 NLP Text Preprocessing

  * Lowercasing
  * Tokenization
  * Stopword Removal
  * Lemmatization
  * Punctuation Removal

* 📊 TF-IDF Feature Extraction

* 🤖 Machine Learning Classification

* 🌐 Flask Web Application

* 💡 Personalized Wellness Suggestions

* 📈 Prediction Confidence Score

* 📜 Prediction History (Optional)

* 🎨 Responsive User Interface

---

# 🛠️ Technologies Used

* Python
* Flask
* Pandas
* NumPy
* Scikit-learn
* NLTK
* Joblib
* HTML5
* CSS3
* JavaScript

---

# 📂 Project Structure

```text
AI-Based-Mental-Health-Analysis/
│
├── app.py
├── train_model.py
├── preprocess.py
├── requirements.txt
├── README.md
├── mental_health.csv
├── model.pkl
├── vectorizer.pkl
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── script.js
│
└── screenshots/
    └── homepage.png
```

---

# 📊 Dataset

The dataset contains text samples labeled with emotions.

| Text                                  | Emotion |
| ------------------------------------- | ------- |
| I feel amazing today!                 | Happy   |
| I don't feel like talking to anyone.  | Sad     |
| I can't stop worrying about tomorrow. | Anxiety |
| My workload is overwhelming.          | Stress  |
| Today was an ordinary day.            | Neutral |

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/AI-Based-Mental-Health-Analysis.git
```

## Move into Project Folder

```bash
cd AI-Based-Mental-Health-Analysis
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🚀 Train the Model

Run:

```bash
python train_model.py
```

This generates:

* model.pkl
* vectorizer.pkl

---

# ▶️ Run the Application

```bash
python app.py
```

Open your browser:

```
http://127.0.0.1:5000
```

---

# 🧠 NLP Pipeline

1. Input text
2. Lowercase conversion
3. Remove punctuation
4. Tokenization
5. Remove stopwords
6. Lemmatization
7. TF-IDF Vectorization
8. Emotion Prediction
9. Sentiment Analysis
10. Display wellness suggestion

---

# 🤖 Machine Learning Model

The project uses:

* TF-IDF Vectorizer
* Logistic Regression Classifier

Alternative models:

* Linear SVM
* Naive Bayes
* Random Forest

---

# 📊 Output Example

### Input

```
I have been feeling overwhelmed with work and cannot relax.
```

### Prediction

```
Emotion:
Stress

Sentiment:
Negative

Confidence:
95%

Suggestion:
Take regular breaks, practice relaxation techniques, and consider talking with someone you trust if the feeling continues.
```

---

# 📸 Screenshots

Add screenshots of your application here.

```
screenshots/homepage.png

screenshots/result.png
```

---

# 📈 Future Enhancements

* Deep Learning (LSTM)
* BERT-based Emotion Detection
* Voice Emotion Analysis
* Chatbot Integration
* Mood Tracking Dashboard
* Daily Mood Journal
* Email Reports
* PDF Report Generation
* User Authentication
* Cloud Deployment
* Mobile Responsive Design
* Dark Mode

---

# 📚 Learning Outcomes

This project demonstrates knowledge of:

* Natural Language Processing (NLP)
* Text Cleaning
* Sentiment Analysis
* Emotion Detection
* Machine Learning
* Classification Algorithms
* TF-IDF Vectorization
* Flask Web Development
* Model Serialization using Joblib

---

# 💻 How It Works

```
User Input
      │
      ▼
Text Preprocessing
      │
      ▼
TF-IDF Vectorization
      │
      ▼
Machine Learning Model
      │
      ▼
Emotion Detection
      │
      ▼
Sentiment Analysis
      │
      ▼
Suggestion Generation
      │
      ▼
Display Result
```

---

# 📄 Requirements

```
Flask
pandas
numpy
scikit-learn
nltk
joblib
```

Install:

```bash
pip install -r requirements.txt
```

---

# 👩‍💻 Author

**Santhiya Sri R**

**B.Tech – Artificial Intelligence and Data Science**

**SNS College of Engineering**

GitHub: https://github.com/santhiya2204

---

# 📜 License

This project is licensed under the **MIT License**.

---

# ⭐ Support

If you found this project helpful:

⭐ Star the repository

🍴 Fork the repository

💡 Contribute improvements

🐞 Report issues

---

## 🙏 Acknowledgements

* Scikit-learn
* NLTK
* Flask
* Python Community
* Open-source NLP resources

Thank you for exploring this project!
