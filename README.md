# 🏥 Health Insurance Premium Predictor — FastAPI

A production-style REST API built with **FastAPI** that predicts health insurance premium categories (**Low / Medium / High**) based on user demographics and lifestyle inputs.

---

## 🚀 Features

- ⚡ FastAPI backend with full REST support (GET, POST, PUT, DELETE)
- 🤖 ML model trained with Random Forest, SVM, XGBoost, and more
- 📊 Feature engineering: BMI, age group, lifestyle risk, city tier
- ✅ Input validation using **Pydantic** models
- 📁 Modular project structure

---

## 🗂️ Project Structure

```
Fast_API/
├── Health_insurance_prdictor/
│   ├── Fast_API_ML_model.py       # FastAPI app with ML inference endpoint
│   ├── Frontend_model.py          # Frontend-facing API routes
│   ├── ML_model_for_FASTAPI.py    # ML model training & pipeline
│   ├── prediction_response.py     # Response schema definitions
│   ├── user_input.py              # User input schema (Pydantic)
│   ├── insurance_dataset.csv      # Training dataset
│   └── requirements.txt           # Project dependencies
│
├── pydantic/
│   ├── 1_why.py                   # Why Pydantic?
│   ├── 2_field_validation.py      # Field-level validation
│   ├── 3_model_validator.py       # Model-level validators
│   ├── 4_computed_field.py        # Computed fields
│   ├── 5_nested_model.py          # Nested Pydantic models
│   ├── 6_sterilization.py         # Serialization examples
│   └── readme.md                  # Pydantic notes
│
├── 1_basic.py                     # FastAPI basics
├── 2_get_method.py                # GET method examples
├── 3_pathquery.py                 # Path & query parameters
├── 4_post_method.py               # POST method examples
├── 5_putmethod.py                 # PUT method examples
├── 6_delete_method.py             # DELETE method examples
├── main.py                        # Main FastAPI entry point
└── patient.json                   # Sample patient data
```

---

## 🧠 ML Model

The prediction model uses the following engineered features:

| Feature | Description |
|---|---|
| `bmi` | Calculated from height & weight |
| `age_group` | young / adult / middle_aged / senior |
| `lifestyle_risk` | low / medium / high (based on BMI + smoking) |
| `city_tier` | 1 / 2 / 3 based on city type |
| `income_lpa` | Annual income in lakhs |
| `occupation` | self_employed / private_job / government_job / student / retired |

**Models evaluated:** Logistic Regression, Random Forest, Gradient Boosting, SVM, XGBoost
**Best model:** SVM — Test Accuracy: ~71%

---

## ⚙️ Setup & Run

### 1. Clone the repository
```bash
git clone https://github.com/khusbu123q/Fast_API.git
cd Fast_API
```

### 2. Create and activate a virtual environment
```bash
python -m venv myenv
source myenv/bin/activate        # Mac/Linux
myenv\Scripts\activate           # Windows
```

### 3. Install dependencies
```bash
pip install -r Health_insurance_prdictor/requirements.txt
```

### 4. Run the API
```bash
uvicorn main:app --reload
```

### 5. Open API docs
Visit: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

## 📬 Sample API Request

```json
POST /predict
{
  "age": 35,
  "weight": 80,
  "height": 1.75,
  "income_lpa": 8.5,
  "smoker": false,
  "city": "Bangalore",
  "occupation": "private_job"
}
```

**Response:**
```json
{
  "insurance_premium_category": "Low"
}
```

---

## 🛠️ Tech Stack

- **Python 3.10+**
- **FastAPI**
- **Pydantic v2**
- **scikit-learn**
- **XGBoost**
- **Pandas / NumPy**
- **Uvicorn**

---

## 👩‍💻 Author

**Khusbu Agarwal**
MSc Big Data Biology — IBAB, Bangalore
[GitHub](https://github.com/khusbu123q)
