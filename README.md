# 🛡️ HireSafe
### AI-Powered Fake Job Posting Detection System

**Detect Fake Jobs. Apply with Confidence.**

HireSafe is a Machine Learning-based web application designed to identify potentially fraudulent job postings. It analyzes job descriptions, company profiles, requirements, and other job-related attributes to predict whether a job opportunity is genuine or potentially fraudulent.

The project combines Natural Language Processing (NLP), Machine Learning, and web technologies to provide an interactive job fraud detection platform.

---

## 📌 Table of Contents

1. Project Overview
2. Key Features
3. Technology Stack
4. System Architecture
5. Machine Learning Workflow
6. Project Structure
7. Installation and Setup
8. Running with Docker
9. API Endpoints
10. Future Improvements

---

## 🚀 Key Features

- Fake and genuine job posting classification.
- NLP-based text analysis.
- Job description and company profile analysis.
- Categorical feature processing.
- Fraud probability prediction.
- Interactive and responsive user interface.
- FastAPI backend integration.
- Docker containerization support.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| NLP | CountVectorizer |
| Feature Encoding | OneHotEncoder |
| ML Algorithm | Logistic Regression |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Model Serialization | Joblib |
| Containerization | Docker |

---

## 🏗️ System Architecture

The application follows this architecture:

```text
             USER
               |
               ▼
       HTML / CSS / JS
               |
               ▼
         FASTAPI BACKEND
               |
               ▼
        INPUT PROCESSING
               |
        ┌──────┴──────┐
        ▼             ▼
   TEXT FEATURES   OTHER FEATURES
        |             |
        ▼             ▼
 CountVectorizer  OneHotEncoder
        |             |
        └──────┬──────┘
               |
               ▼
       LOGISTIC REGRESSION
               |
               ▼
       PREDICTION RESULT
               |
        ┌──────┴──────┐
        ▼             ▼
    GENUINE         FRAUDULENT
        |             |
        └──────┬──────┘
               |
               ▼
       RESULT ON WEBSITE
```

---

## 🧠 Machine Learning Workflow

HireSafe uses a Scikit-learn machine learning pipeline.

| Step | Technique | Purpose |
|---|---|---|
| 1 | Data Preprocessing | Prepare job posting information |
| 2 | CountVectorizer | Convert text into numerical features |
| 3 | OneHotEncoder | Encode categorical features |
| 4 | ColumnTransformer | Combine different feature types |
| 5 | Logistic Regression | Classify job postings |
| 6 | Predict Probability | Estimate fraudulent probability |

The model analyzes the following features:

- Job Title
- Company Profile
- Job Description
- Requirements
- Employment Type
- Required Experience
- Required Education
- Telecommuting
- Company Logo
- Screening Questions

---

## 📂 Project Structure

```text
HireSafe/
│
├── app.py
├── index.html
├── model.pkl
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

| File | Description |
|---|---|
| app.py | FastAPI backend |
| index.html | Frontend interface |
| model.pkl | Trained ML pipeline |
| requirements.txt | Python dependencies |
| Dockerfile | Docker configuration |
| .dockerignore | Docker ignore rules |
| .gitignore | Git ignore rules |
| README.md | Project documentation |

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project

```bash
cd HireSafe
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
uvicorn app:app --reload
```

### 6. Open in Browser

```text
http://127.0.0.1:8000
```

---

## 🐳 Running with Docker

HireSafe supports Docker for application containerization.

### Build Docker Image

```bash
docker build -t hiresafe .
```

### Run Docker Container

```bash
docker run -d -p 8000:8000 --name hiresafe-app hiresafe
```

### Access Application

```text
http://localhost:8000
```

### Useful Docker Commands

| Command | Purpose |
|---|---|
| docker ps | View running containers |
| docker images | View Docker images |
| docker logs hiresafe-app | View application logs |
| docker stop hiresafe-app | Stop container |
| docker start hiresafe-app | Start container |
| docker rm -f hiresafe-app | Remove container |

---

## 🔌 API Endpoints

HireSafe uses FastAPI to communicate between the frontend and machine learning model.

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Loads the homepage |
| GET | /health | Checks model availability |
| POST | /predict | Predicts job authenticity |

The `/predict` endpoint accepts job information in JSON format and returns:

- Fraudulent classification (0 or 1).
- Estimated fraudulent probability.

---

## 🔮 Future Improvements

- Improve model performance through experimentation.
- Add more machine learning algorithms for comparison.
- Implement advanced NLP techniques.
- Add prediction history and analytics.
- Deploy the application to a cloud platform.
- Improve model explainability.

---

## ⚠️ Disclaimer

HireSafe is an educational machine learning project. Its predictions are estimates and do not guarantee whether a job posting is genuine or fraudulent. Always verify employers independently before sharing personal information or making payments.

---

## 👨‍💻 Project

**Project Name:** HireSafe

**Category:** Machine Learning / Natural Language Processing

**Purpose:** Fake Job Posting Detection

**Built With:** Python, Scikit-learn, FastAPI, HTML, CSS, JavaScript and Docker.

---

### 🛡️ HireSafe
**Detect Fake Jobs. Apply with Confidence.**
