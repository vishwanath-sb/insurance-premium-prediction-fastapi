# Insurance Premium Category Prediction

A web application that predicts insurance premium categories based on user information. Built with FastAPI for the backend and Streamlit for the frontend.

## What It Does

Enter your details (age, weight, income, etc.) and the app predicts whether you'd fall into a Low, Medium, or High premium category. The model runs on a REST API backend with a simple web interface.

## Project Structure

```
project/
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── model/
│   ├── schema/
│   └── config/
├── frontend/
│   ├── app.py
│   └── requirements.txt
└── docker-compose.yml
```

## Quick Start

### Option 1: Docker (Easiest)

If you have Docker installed, just run:

```bash
docker compose up --build
```

Then open:
- Frontend: http://localhost:8501
- API Docs: http://localhost:8000/docs

To stop everything:
```bash
docker compose down
```

### Option 2: Run Locally

**Backend Setup:**

```bash
cd backend
python -m venv myenv
myenv\Scripts\activate       # On Windows PowerShell
pip install -r requirements.txt
uvicorn app:app --reload
```

The API will be available at http://127.0.0.1:8000

**Frontend Setup (new terminal):**

```bash
cd frontend
python -m venv myenv
myenv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

The UI will open at http://localhost:8501

## API Reference

### Basic Endpoints

**GET /** - Simple greeting message

**GET /health** - Check if the service is running and the model is loaded

**POST /predict** - Get premium prediction

Example request:
```json
{
  "age": 30,
  "weight": 65,
  "height": 1.7,
  "income_lpa": 10.0,
  "smoker": false,
  "city": "Mumbai",
  "occupation": "private_job"
}
```

Example response:
```json
{
  "response": {
    "predicted_category": "Medium",
    "confidence": 0.85,
    "class_probabilities": {
      "Low": 0.10,
      "Medium": 0.85,
      "High": 0.05
    }
  }
}
```

## Built With

- Python
- FastAPI - REST API framework
- Streamlit - Web UI
- Scikit-learn - ML model
- Docker - Containerization

## Author

Vishwanath Bhavimani