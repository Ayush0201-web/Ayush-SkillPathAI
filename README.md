======================================================
               SKILLPATH AI - PROJECT SUBMISSION
======================================================
Project Title: SkillPath AI - AI Career Path Recommendation System
Student Name: Ayush Kumar Ballu
University Roll No. 2232085
Dept. - B. Tech (CSE)
Status: SOURCE CODE INCLUDED / RUN LOCALLY

--- IMPORTANT NOTE TO EVALUATORS ---
SkillPath AI is a full-stack AI-based career recommendation web application.
The project includes a React frontend, a Node.js/Express backend, and a
Python Flask machine learning service using an XGBoost model.

This project is intended to be evaluated from the included source code folder:

    skillpath-ai/

The application requires Node.js, Python, MongoDB, and the required project
dependencies to run locally. Generative AI summaries use Cloudflare Workers AI
credentials configured in the backend environment file.

Please find all required resources below to evaluate the project:

1. SOURCE CODE
   The complete project source code is included in:
   [ skillpath-ai ]

2. PROJECT README
   Additional setup and project details are available in:
   [ skillpath-ai/README.md ]

3. MACHINE LEARNING MODEL
   The trained XGBoost model and preprocessing artifacts are included in:
   [ skillpath-ai/ml_service/artifacts ]

4. DATASET
   The dataset used by the backend/ML workflow is included in:
   [ skillpath-ai/backend/Dataset/ai_skill_predictor_dataset.csv ]

======================================================
               PROJECT ARCHITECTURE & SOURCE CODE
======================================================

[ FRONTEND ARCHITECTURE ]
Tech Stack: React.js, Vite, Tailwind CSS, Framer Motion, Lucide React
Description: A responsive web interface for user registration, login,
domain selection, skill input, AI career prediction results, and history.

skillpath-ai/frontend/
|-- public/                  # Static files and icons
|-- src/
|   |-- assets/              # Images and frontend assets
|   |-- components/          # Reusable React components
|   |   |-- Navbar.jsx
|   |   |-- ProtectedRoute.jsx
|   |-- context/             # Authentication and theme context
|   |   |-- AuthContext.jsx
|   |   |-- ThemeContext.jsx
|   |-- data/                # Career/domain/course data
|   |   |-- courses.js
|   |   |-- domains.js
|   |-- pages/               # Main application screens
|   |   |-- LandingPage.jsx
|   |   |-- LoginPage.jsx
|   |   |-- RegisterPage.jsx
|   |   |-- DashboardPage.jsx
|   |   |-- DomainSelection.jsx
|   |   |-- SkillInput.jsx
|   |   |-- ResultsPage.jsx
|   |   |-- HistoryPage.jsx
|   |   |-- AboutPage.jsx
|   |-- utils/               # Frontend helper logic
|   |   |-- predictCareer.js
|   |-- App.jsx              # Application routing and layout
|   |-- main.jsx             # React entry point
|-- index.html               # Vite HTML template
|-- package.json             # Frontend dependencies and scripts
|-- vite.config.js           # Vite configuration


[ BACKEND ARCHITECTURE ]
Tech Stack: Node.js, Express.js, MongoDB, Mongoose, JWT, bcryptjs
Description: REST API for authentication, prediction history, backend routing,
MongoDB storage, and integration with the Flask ML service and Cloudflare AI.

skillpath-ai/backend/
|-- server.js                # Main Express server
|-- package.json             # Backend dependencies and scripts
|-- .env                     # Backend environment configuration
|-- middleware/
|   |-- auth.js              # JWT authentication middleware
|-- models/
|   |-- User.js              # User schema/model
|   |-- Prediction.js        # Prediction history schema/model
|-- routes/
|   |-- auth.js              # Register/login routes
|   |-- predict.js           # Prediction and history routes
|-- Dataset/
|   |-- ai_skill_predictor_dataset.csv
|-- test_api.js              # API testing helper
|-- test_cf.js               # Cloudflare AI testing helper
|-- test_groq.js             # AI testing helper


[ MACHINE LEARNING SERVICE ]
Tech Stack: Python, Flask, Pandas, NumPy, Scikit-learn, XGBoost, Joblib
Description: Separate Flask microservice that loads trained model artifacts
and returns top career predictions based on academic, soft-skill, and
technical-skill inputs.

skillpath-ai/ml_service/
|-- app.py                   # Flask prediction API running on port 5001
|-- train_model.py           # Model training script
|-- artifacts/
|   |-- feature_names.pkl
|   |-- label_encoder.pkl
|   |-- preprocessor.pkl
|   |-- xgboost_model.json


[ ROOT PROJECT FILES ]
skillpath-ai/
|-- README.md                # Main project documentation
|-- package.json             # Root npm workspace configuration
|-- package-lock.json        # Locked Node.js dependencies
|-- backend/                 # Express backend
|-- frontend/                # React frontend
|-- ml_service/              # Flask ML service

======================================================
                    HOW TO RUN LOCALLY
======================================================

Prerequisites:
1. Node.js installed
2. Python 3.8 or higher installed
3. MongoDB installed and running locally
4. Internet access and valid Cloudflare AI credentials for AI summaries

Step 1: Open a terminal in the project root:
    cd skillpath-ai

Step 2: Install Node.js dependencies:
    npm install

Step 3: Start MongoDB locally:
    mongodb://127.0.0.1:27017/skillpath

Step 4: Start the Python ML service in a separate terminal:
    cd skillpath-ai/ml_service
    python -m venv venv
    venv\Scripts\activate
    pip install flask flask-cors pandas numpy joblib xgboost scikit-learn
    python app.py

The ML service runs on:
    http://127.0.0.1:5001

Step 5: Start the web application from the project root:
    cd skillpath-ai
    npm run dev

The frontend runs on:
    http://localhost:5173

The Node.js backend runs on:
    http://localhost:5000

======================================================
                       KEY FEATURES
======================================================

1. User registration and login using JWT authentication
2. Skill assessment form with domain-specific inputs
3. AI/ML-based career path prediction using XGBoost
4. Top career recommendations with confidence scores
5. Personalized AI-generated improvement summary
6. Prediction history stored in MongoDB
7. Responsive React frontend with modern UI design

======================================================
Thank you for reviewing SkillPath AI!
======================================================
