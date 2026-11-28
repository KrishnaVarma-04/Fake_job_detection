# Fake_job_detection
HireSafe is an ML-powered web application that detects potentially fraudulent job postings using NLP and Logistic Regression, helping job seekers identify suspicious opportunities and make safer career decisions.

HireSafe -- Fake Job Posting Detection System
Detect fake jobs. Apply with confidence.

HireSafe is a machine-learning web application that analyzes job
advertisements and estimates whether a posting may be fraudulent. It is
designed to help job seekers recognize suspicious listings and make more
informed decisions.

The application accepts details such as the job title, company profile,
job description, requirements, employment type, required experience,
education level, and selected job-posting indicators. It sends these
details to a trained machine-learning pipeline and displays the
prediction with the estimated probability of the fraudulent class.
Important: HireSafe is a screening aid, not a guarantee that a job
is genuine or fraudulent. Always verify the employer independently.
Never pay money to obtain a job, and do not share sensitive personal
or financial information with unverified recruiters.

Features
- Predicts whether a job posting is potentially fraudulent or likely
  genuine.
- Combines job title, company profile, description, and requirements
  for text analysis.
- Processes categorical job attributes such as employment type,
  experience, and education.
- Uses numerical indicators for remote work, company logo presence,
  and screening questions.
- Displays the predicted fraudulent-class probability.
- Provides an interactive web interface built with HTML, CSS, and
  JavaScript.
- Serves predictions through a FastAPI backend.
- Supports running the application in Docker.
Technology Stack
  Area                     Technologies
  Programming language     Python
Data handling            Pandas, NumPy
Machine learning         Scikit-learn, Logistic Regression
Text processing          CountVectorizer
Categorical processing   OneHotEncoder
Backend/API              FastAPI, Uvicorn
Frontend                 HTML, CSS, JavaScript
Model persistence        Joblib
Containerization         Docker
How It Works
1. Enter job details: The user enters the job title, company
   profile, description, requirements, and other available attributes.
2. Prepare the input: The backend combines the text fields into one
   text feature and creates a data row with the categorical and
   numerical features.
3. Process the features: The trained pipeline applies
   CountVectorizer to the text, OneHotEncoder to categorical fields,
   and passes through the numerical indicators.
4. Predict: The Logistic Regression classifier estimates the
   probability for the fraudulent class.
5. Show the result: The frontend displays the classification and
   the estimated fraudulent probability.
The model was trained using the fraudulent target column from the Fake
Job Postings dataset. The notebook uses a stratified train/test split
and evaluates predictions with a classification report.
Project Structure
HireSafe/
│
├── app.py              # FastAPI application and prediction endpoint
├── index.html          # Frontend interface
├── model.pkl           # Trained machine-learning pipeline
├── requirements.txt    # Python dependencies
├── Dockerfile          # Docker image configuration
├── .dockerignore       # Files excluded from Docker build context
├── .gitignore          # Files excluded from Git
└── README.md           # Project documentation
Make sure model.pkl is in the same project directory as app.py. The
backend loads this file when the application starts.
Run Locally
1. Clone the repository
git clone <your-repository-url>
cd HireSafe
2. Create and activate a virtual environment (recommended)
Windows PowerShell:
python -m venv .venv
.venv\Scripts\Activate.ps1
If PowerShell blocks script execution, you can activate the environment
using Command Prompt instead:
.venv\Scripts\activate.bat
3. Install dependencies
pip install -r requirements.txt
For reproducible results, use a compatible Python and scikit-learn
version. Ideally, use the same scikit-learn version that was used to
train and save model.pkl.
4. Start the application
uvicorn app:app --reload
5. Open HireSafe
Open this address in your browser:
http://127.0.0.1:8000
The API documentation is available at:
http://127.0.0.1:8000/docs
Run with Docker
Make sure Docker Desktop is installed and running.
1. Build the image
Run this command from the folder containing the Dockerfile:
docker build -t hiresafe .
2. Start the container
docker run -d --name hiresafe-app -p 8000:8000 hiresafe
3. Open the application
http://localhost:8000
Useful Docker commands
docker ps
docker logs hiresafe-app
docker stop hiresafe-app
docker start hiresafe-app
docker rm -f hiresafe-app
The Docker build must include app.py, index.html,
requirements.txt, and model.pkl. Do not exclude model.pkl in
.dockerignore.
API Reference
Check application and model status
GET /
GET /health
The /health endpoint reports whether the model was loaded
successfully.
Get a job-posting prediction
POST /predict
Content-Type: application/json
Example request:
{
  "title": "Data Entry Associate",
  "company_profile": "Example company profile",
  "description": "Details about the job role and responsibilities",
  "requirements": "Basic computer skills and communication skills",
  "employment_type": "Full-time",
  "required_experience": "Entry level",
  "required_education": "Bachelor's Degree",
  "telecommuting": 0,
  "has_company_logo": 1,
  "has_questions": 0
}
The endpoint returns the predicted class and estimated probability for
the fraudulent class. The frontend uses these values to display the
result.
Dataset and Model Notes
The training notebook loads the Fake Job Postings dataset
(fake_job_postings.csv) from the Kaggle dataset
shivamb/real-or-fake-fake-jobposting-prediction.

The notebook: - Combines title, company_profile, description, and
requirements into a single text column. - Fills missing categorical
values with Unknown. - Uses fraudulent as the target variable. -
Splits the data into training and test sets with an 80/20 split and
stratification. - Uses CountVectorizer with English stop words and a
maximum of 5,000 features. - Uses OneHotEncoder with unknown-category
handling. - Passes the numerical indicators through the preprocessing
pipeline. - Trains Logistic Regression with max_iter=1000 and
class_weight='balanced'. - Saves the fitted pipeline as model.pkl
using Joblib.

The model file is required for prediction. A model saved with one
scikit-learn version may not load reliably with a substantially
different version.
Troubleshooting
- Model not found: Confirm that model.pkl is in the same
  directory as app.py.
- Model loading error: Check Python and scikit-learn version
  compatibility with the environment used to save the model.
- Cannot connect to the website: Confirm that Uvicorn is running
  and visit the correct local address.
- Docker container exits: Check the logs with
  docker logs hiresafe-app.
- Prediction error: Confirm that the input field names and feature
  categories match the model's training pipeline.
Future Improvements
Possible future enhancements include adding more model evaluation
metrics, improving the explanation of prediction results, providing
stronger input validation, and deploying the application to a hosted
environment.
Disclaimer
HireSafe is an educational machine-learning project. Its predictions are
based on patterns learned from the training dataset and may be
incorrect. The displayed probability is a model estimate, not a verified
measure of real-world risk. Users should independently research
employers and job offers before taking action.
HireSafe -- Detect Fake Jobs. Apply with Confidence.
