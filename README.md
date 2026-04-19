# 🩺 HealthCare ChatBot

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

---

## 📁 Project Structure

HealthCare-ChatBot/
├── app.py                      # Main Flask application
├── Data/
│   ├── Training.csv
│   └── Testing.csv
├── MasterData/
│   ├── symptom_Description.csv
│   ├── symptom_severity.csv
│   └── symptom_precaution.csv
├── templates/
│   └── index.html              # Frontend template
├── static/                     # (Optional) CSS/JS files
├── requirements.txt
└── README.md


---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/HealthCare-ChatBot.git
cd HealthCare-ChatBot

📊 Dataset
The model is trained on a Disease Prediction Dataset containing:

132 symptoms
41 possible diseases
Training and Testing CSV files
Symptom descriptions, severity levels, and precautions

Note: Make sure all CSV files are placed in the correct folders (Data/ and MasterData/).

🔧 How It Works

User Onboarding: Collects basic information (name, age, gender)
Symptom Input: User describes symptoms in natural language
Symptom Extraction: Uses synonym mapping + fuzzy matching
Initial Prediction: Random Forest model predicts possible disease
Guided Questions: Asks about additional related symptoms (up to 8)
Final Diagnosis: Shows disease name, confidence, description & precautions
