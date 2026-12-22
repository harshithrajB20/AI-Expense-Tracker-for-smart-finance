# AI-Powered Expense Tracker for Smart Finance

### An Intelligent Financial Management System Powered by Machine Learning

An AI-powered personal finance management application designed to help users understand, monitor, and optimize their financial health. Unlike traditional expense trackers, this application integrates **six specialized Machine Learning models** to deliver predictive insights, detect unusual spending patterns, evaluate financial health, and generate personalized budgeting recommendations.

The platform combines data-driven analytics with intelligent financial recommendations to help users make informed financial decisions, improve savings habits, and manage expenses more effectively.

---

## Key Features

- **Expense & Disposable Income Prediction:** Predicts disposable income based on income, rent, savings, and spending patterns.
- **Overspending Detection:** Identifies potential overspending behaviour and helps users recognize unhealthy financial habits.
- **Financial Anomaly Detection:** Detects unusual financial patterns using unsupervised machine learning.
- **Savings Goal Evaluation:** Evaluates whether users are on track to achieve their savings targets.
- **Financial Health Scoring:** Generates a predictive financial health score using multiple financial indicators.
- **Personalized Budget Recommendations:** Provides tailored spending and savings recommendations based on individual financial behaviour.

---

## The AI Core: Six Machine Learning Models

The application uses six specialized ML models, each designed to address a different aspect of personal financial management.

### 1. Random Forest Regressor – Disposable Income Prediction

Predicts a user's disposable income by analysing key financial indicators, including:

- Monthly income
- Rent and essential expenses
- Non-essential expenses
- Savings efficiency

The model helps users estimate the amount of money available after accounting for their financial commitments, supporting better financial planning.

### 2. XGBoost Classifier – Overspending Detection

Identifies users who may be exhibiting overspending behaviour.

The model analyses financial and behavioural indicators such as:

- Total monthly expenses
- Rent-to-income ratio
- Savings efficiency
- Spending patterns

It classifies financial behaviour into two categories: **Overspending** and **Not Overspending**, enabling proactive financial awareness.

### 3. Isolation Forest – Financial Anomaly Detection

Uses unsupervised machine learning to identify unusual financial behaviour without requiring predefined anomaly labels.

It analyses income, expenses, savings efficiency, and expense ratios to identify potentially abnormal financial patterns, including excessive spending and irregular savings behaviour.

### 4. Decision Tree Classifier – Savings Goal Evaluation

Evaluates whether users are likely to achieve their savings targets.

The model considers factors such as disposable income and potential savings to classify savings performance into:

- Savings Target Achieved
- Savings Target Not Achieved

This provides a straightforward way to assess savings efficiency and identify opportunities for improvement.

### 5. XGBoost Regressor – Financial Health Score Prediction

Predicts a composite Financial Health Score using monthly financial data.

The model captures complex relationships between:

- Income
- Expenses
- Debt
- Savings efficiency

The implemented model achieved an **R² score of 0.97** on the reported evaluation dataset, demonstrating strong predictive performance. Actual performance may vary across datasets.

### 6. Random Forest Regressor – Personalized Spending Recommendations

Generates personalized budgeting and savings recommendations based on users' financial profiles.

The model incorporates:

- Financial feature engineering
- Savings gap analysis
- Expense ratios
- Behavioural clustering
- Savings prediction

It supports personalized spending allocation across categories such as rent, groceries, savings, and other expenses.

---

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | Streamlit |
| Backend | Python, Django |
| API Development | Django REST Framework |
| Database | MySQL |
| Machine Learning | Scikit-learn, XGBoost |
| Data Processing | Pandas, NumPy |
| Model Serialization | Pickle / Joblib |
| Version Control | Git, GitHub |

---

## System Architecture

The application follows a full-stack architecture integrating a Streamlit frontend, Django backend, MySQL database, and machine learning models.

### Application Workflow

1. **User Interaction:** Users interact with the Streamlit frontend to enter and view their financial information.
2. **API Communication:** Streamlit sends requests to the Django REST Framework backend.
3. **Data Management:** Django retrieves and manages the required financial information through MySQL.
4. **Model Processing:** The backend loads the appropriate pre-trained machine learning model.
5. **Prediction & Analysis:** Financial data is processed to generate predictions, classifications, scores, and recommendations.
6. **Result Visualization:** The backend returns the results to Streamlit for presentation through the user interface.

---

## Project Setup & Installation

Follow the instructions below to configure and run the application locally.

### Prerequisites

Ensure the following tools are installed:

- Python 3.8 or above
- Git
- MySQL Server
- pip (Python package manager)

### 1. Clone the Repository

```bash
git clone https://github.com/harshithrajB20/AI-Expense-Tracker.git

cd AI-Expense-Tracker
```

### 2. Backend Setup

Navigate to the backend directory and create a virtual environment.

```bash
cd Expense-Tracker

python -m venv venv
```

Activate the virtual environment.

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

Install the required dependencies.

```bash
pip install -r requirements.txt
```

### 3. Database Configuration

Start your MySQL server and create the project database.

```sql
CREATE DATABASE budget_db;
```

Configure your database credentials using environment variables in a `.env` file.

```env
DB_NAME=budget_db
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_HOST=localhost
DB_PORT=3306
```

Ensure Django is configured to load these environment variables.

**Important:** Never commit your `.env` file or database credentials to GitHub.

### 4. Apply Database Migrations

```bash
python manage.py makemigrations

python manage.py migrate
```

### 5. Start the Django Backend

```bash
python manage.py runserver
```

Backend URL:

`http://127.0.0.1:8000`

### 6. Frontend Setup

Open a separate terminal and navigate to the frontend directory from the project root.

```bash
cd frontend
```

Install the frontend dependencies.

```bash
pip install -r requirements.txt
```

Start the Streamlit application.

```bash
streamlit run main.py
```

Frontend URL:

`http://localhost:8501`

### 7. Run the Application

Ensure both the Django backend and Streamlit frontend are running.

Open your browser and navigate to:

`http://localhost:8501`

You can now interact with the AI-powered expense tracking application.

---

## Future Enhancements

The project can be extended with the following capabilities:

- **Real-Time Financial Data Integration:** Integrate banking APIs such as Plaid, where available, for automated transaction tracking.
- **Advanced Data Visualization:** Introduce enhanced dashboards and interactive visualizations for deeper financial insights.
- **Mobile Application:** Develop a dedicated mobile application for convenient financial management.
- **Cloud Deployment:** Deploy the application using cloud platforms such as AWS or Google Cloud.
- **Enhanced Model Evaluation:** Continuously evaluate and improve model performance using additional datasets and validation techniques.

---

## Project Objective

The primary objective of this project is to demonstrate how Artificial Intelligence and Machine Learning can be applied to personal financial management.

By combining predictive analytics, anomaly detection, and personalized recommendations, the application aims to transform traditional expense tracking into a more intelligent and proactive financial planning experience.

---

## Author

**Harshith Raj**

GitHub: [@harshithrajB20](https://github.com/harshithrajB20)

---

*Developed as an AI-powered full-stack project integrating Machine Learning, Django, Streamlit, and MySQL.*
