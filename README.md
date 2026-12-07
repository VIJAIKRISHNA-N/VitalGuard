# 🏥 VitalGuard – AI-Based Remote ICU Monitoring System

**An AI-Powered Predictive Triage and Real-Time Vital Signs Monitoring Platform for ICU Environments**

## 📌 Overview

**VitalGuard** is a full-stack, AI-driven remote ICU monitoring platform designed to continuously monitor patient vital signs, assess potential health risks, and generate intelligent alerts.

The system integrates an **XGBoost-based machine learning model** with a modern React dashboard to provide real-time patient monitoring, predictive risk classification, and centralized ICU management.

VitalGuard aims to support healthcare professionals by presenting patient health information in an organized and accessible interface.

---

## 🏗️ System Architecture

VitalGuard follows a four-layer ICU intelligence architecture.

| Layer | Component | Description |
|---|---|---|
| Layer 1 | ICU Command Center | Centralized dashboard for monitoring multiple patients and their health status. |
| Layer 2 | Smart Triage Core | XGBoost-based machine learning engine for predicting patient health risks. |
| Layer 3 | Patient Intelligence Panel | Displays individual patient vital signs, historical trends, and health information. |
| Layer 4 | Intelligent Alert Engine | Generates and maintains alerts based on predicted patient risk levels. |

### 🔄 Data Flow

```text
Patient Vital Signs
        |
        v
Vitals Data Collection / Simulation
        |
        v
Feature Engineering & Preprocessing
        |
        v
XGBoost Prediction Engine
        |
        v
Risk Classification
        |
        v
Intelligent Alert Generation
        |
        v
React Monitoring Dashboard
```

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 18 | Component-based user interface |
| Vite | Frontend development and build tooling |
| React Router DOM | Client-side navigation |
| Chart.js | Vital signs visualization |
| react-chartjs-2 | React integration for Chart.js |
| Tailwind CSS | Responsive UI styling |
| Axios | Backend API communication |
| Lucide React | Interface icons |

### Backend

| Technology | Purpose |
|---|---|
| FastAPI | REST API development |
| Uvicorn | ASGI application server |
| XGBoost | Machine learning-based risk prediction |
| Scikit-learn | ML preprocessing and evaluation |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Firebase Admin | Firebase authentication and database integration |
| Pydantic | Request and response validation |

---

## 📁 Project Structure

```text
vitalguard2/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── data/
│   ├── ml/
│   │   └── model.pkl
│   ├── models/
│   ├── routers/
│   └── services/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── router/
│   │   └── utils/
│   │
│   ├── index.html
│   ├── vite.config.js
│   └── tailwind.config.js
│
└── README.md
```

---

## 🚀 Getting Started

Follow these instructions to set up and run VitalGuard locally.

### Prerequisites

Ensure the following tools are installed:

- Node.js v18 or later
- npm
- Python 3.9 or later
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/VIJAIKRISHNA-N/vitalguard2.git
cd vitalguard2
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI development server:

```bash
uvicorn main:app --reload
```

The backend will be available at:

- **API Base URL:** http://localhost:8000
- **Swagger API Documentation:** http://localhost:8000/docs

### 3. Set Up the Frontend

Open a new terminal and navigate to the frontend directory:

```bash
cd vitalguard2/frontend
```

Install the dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

Access the application at:

**http://localhost:5173**

---

## 📡 API Endpoints

The backend exposes REST API endpoints for patient management, vital monitoring, predictions, and alerts.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend health check |
| GET | `/health` | System status |
| GET / POST | `/patients` | Patient management |
| GET | `/vitals` | Retrieve patient vital signs |
| GET | `/prediction` | Generate ML-based risk predictions |
| GET | `/alerts` | Retrieve generated alerts |
| GET | `/forecast` | Retrieve vital signs forecasts |
| GET | `/simulation` | Access simulated vital sign data |
| GET | `/reports` | Generate patient monitoring reports |

---

## 🤖 Machine Learning Model

VitalGuard integrates an **XGBoost Classifier** to estimate patient health risks based on vital sign measurements.

### Model Specifications

| Parameter | Description |
|---|---|
| Algorithm | XGBoost Classifier |
| Input Features | Heart Rate, Blood Pressure, SpO₂, Respiratory Rate, Temperature |
| Prediction Output | Risk score and risk classification |
| Risk Categories | Low, Medium, High, Critical |
| Model File | `backend/ml/model.pkl` |

### Prediction Workflow

1. Collect patient vital sign measurements.
2. Preprocess and transform the input features.
3. Pass the processed data to the trained XGBoost model.
4. Generate the predicted risk score.
5. Classify the patient into an appropriate risk category.
6. Display the prediction and associated alerts on the dashboard.

**Note:** The predictions are intended for academic and research purposes and should not replace professional medical assessment or clinical decision-making.

---

## ✨ Key Features

- **Centralized ICU Monitoring:** Monitor multiple patients through a unified dashboard.
- **Predictive Health Assessment:** Estimate patient risk using an XGBoost machine learning model.
- **Real-Time Vital Monitoring:** Track essential patient vital signs.
- **Intelligent Alerts:** Generate alerts based on patient risk classifications.
- **Patient-Level Insights:** View individual patient information and vital trends.
- **Visual Analytics:** Present patient monitoring data through interactive charts.
- **REST API Integration:** Connect the React frontend with the FastAPI backend.

---

## 👤 Project Author

**Vijai Krishna N**

- GitHub: [@VIJAIKRISHNA-N](https://github.com/VIJAIKRISHNA-N)
- Repository: [VitalGuard](https://github.com/VIJAIKRISHNA-N/vitalguard2)

---

## 📄 License

This project is intended for academic and research purposes.
