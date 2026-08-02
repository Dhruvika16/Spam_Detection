# Spam Detection

A Streamlit app that classifies messages as **Spam** or **Not Spam** using NLP and machine learning.

## 🔧 Tech Stack
- Python
- Scikit-learn (TF-IDF + Naive Bayes + Logistic Regression)
- Streamlit

## 🧠 How It Works
1. The SMS spam dataset is loaded and preprocessed.
2. Two models are trained via TF-IDF pipelines: **Multinomial Naive Bayes** and **Logistic Regression**.
3. Whichever model scores higher accuracy is automatically selected for predictions.
4. Users type a message and get an instant spam/not-spam result with a confidence %.
5. A running prediction history is shown during the session.

## 🚀 Live Demo
[Try it here](https://spamdetection-rk3rkqqqp2auke8kpchxjr.streamlit.app/)

## ▶️ Run Locally
```bash
git clone https://github.com/Dhruvika16/Spam_Detection.git
cd Spam_Detection
pip install -r requirements.txt
streamlit run app.py
```

## 📄 License
Open source and free to use.
