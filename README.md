 HealthCare ChatBot

An intelligent Flask-based healthcare chatbot that predicts possible diseases based on user symptoms using Machine Learning. It guides users through a conversational flow and provides precautions and descriptions for the predicted condition.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Flask](https://img.shields.io/badge/Flask-2.x-green)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange)
![Pandas](https://img.shields.io/badge/Pandas-2.x-blue)

---

## ✨ Features

- **Conversational Interface**: Interactive step-by-step symptom collection
- **Symptom Extraction**: Handles natural language input with synonym support and fuzzy matching
- **Machine Learning Model**: Trained Random Forest Classifier for disease prediction
- **Guided Symptom Refinement**: Asks follow-up yes/no questions to improve accuracy
- **Personalized Experience**: Collects name, age, gender, and lifestyle information
- **Detailed Results**: Shows disease description, confidence score, and precautions
- **User-Friendly**: Clean web interface with session management

---

## 🛠️ Tech Stack

- **Backend**: Flask (Python)
- **Machine Learning**: scikit-learn (RandomForestClassifier)
- **Data Processing**: Pandas, NumPy
- **Session Management**: Flask-Session
- **Frontend**: HTML + Jinja2 templates
- **Others**: difflib, re (for symptom extraction)

-----
