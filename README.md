# ❤️ AI Heart Disease Predictor

An AI-powered Heart Disease Prediction System developed using Machine Learning and Flask. This project predicts the likelihood of heart disease based on user health parameters and provides instant prediction results through an interactive web interface.

---

# 📖 About the Project

I developed this project to demonstrate the practical application of Machine Learning in the healthcare domain. The system analyzes user health information and predicts the possibility of heart disease using a trained XGBoost model. The application is designed with a clean, responsive interface to make predictions simple and user-friendly.

---

# ✨ Features

- ❤️ Heart Disease Risk Prediction
- 🤖 Machine Learning Model (XGBoost)
- 🌐 Flask Web Application
- 📊 Instant Prediction Results
- 📱 Responsive User Interface
- 📄 Downloadable Health Report
- ⚡ Fast and Accurate Prediction

---

# 🛠️ Tech Stack

- Python
- Flask
- HTML5
- CSS3
- JavaScript
- XGBoost
- Scikit-learn

---

# 📂 Project Structure

```
AI-Heart-Disease-Predictor
│── app.py
│── requirements.txt
│── README.md
│── static/
│── templates/
│── xgboost2.0_model.pkl
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/AnkitaBhaskarr/AI-Heart-Disease-Predictor.git
```

Go to project folder

```bash
cd AI-Heart-Disease-Predictor
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python app.py
```

---

# ⚙️ How It Works

1. User enters health details.
2. Input data is validated and processed.
3. The trained XGBoost model predicts heart disease risk.
4. The prediction result is displayed instantly.
5. The user can view the prediction and health report.

---

# 🎯 Project Objectives

- Detect heart disease risk at an early stage.
- Apply Machine Learning to solve a healthcare problem.
- Build a simple and user-friendly web application.
- Improve awareness through AI-based prediction.

---

# 🔮 Future Enhancements

- User Login & Authentication
- Cloud Deployment
- Higher Model Accuracy
- Mobile Application
- Doctor Recommendation System

---

## Gemini API Setup

This project uses the Google Gemini API to generate AI-powered lifestyle recommendations in the PDF report.

Before running the project:

1. Get a Gemini API key from Google AI Studio.
2. Open `static/index.js`.
3. Replace:

```javascript
const apiKey = "YOUR_GEMINI_API_KEY";
```

Replace "YOUR_GEMINI_API_KEY" with your own Gemini API key.

Without a valid API key, the heart disease prediction works, but AI-generated PDF recommendations will not be available.

---

# 👩‍💻 Developed By

**Ankita Bhaskar**

---

# 📄 License

This project is developed for educational and learning purposes.
