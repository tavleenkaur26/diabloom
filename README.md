# DiaBloom – Explainable Glucose Forecasting for Type 1 Diabetes

**An end-to-end machine learning application for short-term glucose forecasting, hypoglycemia risk estimation, and explainable predictions.**

DiaBloom is a project exploring how machine learning can help people with Type 1 Diabetes better understand and anticipate changes in their glucose levels.

It combines time-series forecasting, explainable AI, CGM data processing, meal intelligence, and full-stack development into a single application.

## Why DiaBloom?

Managing Type 1 Diabetes involves continuously interpreting glucose readings, insulin activity, meals, and other factors.

Rather than looking only at current glucose levels, DiaBloom focuses on a simple question:

**Where might my glucose be in the next 30 minutes?**

The system uses historical CGM readings and engineered features to forecast future glucose levels and identify patterns associated with potential hypoglycemia risk.

## Features

### Glucose Forecasting
- Forecasts glucose levels 30 minutes into the future.
- Uses a two-layer LSTM neural network built with PyTorch.
- Processes the previous two hours of CGM readings.
- Incorporates glucose trends, variability, time-of-day patterns, and Insulin-on-Board (IOB).
- Generates glucose predictions and prototype risk alerts.

### Explainable AI
DiaBloom uses SHAP to examine the features contributing to individual predictions.

The aim is to make model predictions easier to interpret rather than presenting users with unexplained glucose estimates.

The explanation layer examines factors such as:
- Recent glucose rises and falls.
- Short-term glucose variability.
- Time-of-day patterns.
- Estimated active insulin.

### Meal Intelligence
Users can describe meals in natural language or provide meal images.

For example:

> 2 rotis, dal, rice and a glass of milk

The application uses AI-based processing to estimate:
- Carbohydrates
- Glycemic index
- Protein and fat
- Expected glucose impact

Meal text processing and image recognition are powered by LLM and vision model integrations.

### Personal CGM Integration
- Supports Medtronic MiniMed 780G CareLink exports.
- Processes Guardian 4 CGM readings.
- Supports personal glucose data import for inference and application demonstrations.
- Stores readings and prediction history using Supabase and PostgreSQL.

## How It Works

```text
CGM Data
    |
    v
Data Processing & Feature Engineering
    |
    v
LSTM Glucose Forecasting
    |
    v
SHAP Explainability
    |
    v
Risk Assessment
    |
    v
Context Integration
(Meals and available signals)
    |
    v
FastAPI Backend
    |
    v
Next.js Dashboard
```

## Machine Learning Pipeline

### Datasets

**OhioT1DM**
- Real-world Type 1 Diabetes dataset.
- Includes continuous glucose monitoring and insulin pump records.
- Used for model training and evaluation.

**D1NAMO**
- Real-world dataset containing glucose and other diabetes-related measurements.
- Used for additional evaluation and cross-dataset experimentation.

**Personal CGM Data**
- Medtronic MiniMed 780G CareLink export.
- Used for qualitative inference and application demonstrations, separately from public-dataset model training.

### Feature Engineering

The forecasting pipeline uses nine engineered features:

| Feature | Description |
|---|---|
| `glucose_norm` | Normalised glucose values |
| `delta_1` | Immediate glucose change |
| `delta_3` | Short-term glucose change |
| `delta_6` | Medium-term glucose change |
| `rolling_mean_12` | One-hour rolling glucose average |
| `rolling_std_12` | Glucose variability |
| `hour_sin` / `hour_cos` | Cyclical time-of-day encoding |
| `iob_norm` | Normalised Insulin-on-Board estimate |

### Model Architecture

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Architecture | Two-layer LSTM |
| Hidden size | 64 |
| Dropout | 0.2 |
| Forecast horizon | 30 minutes |
| Input window | 24 readings (2 hours) |
| Parameters | 54,593 |

## Model Evaluation

The current model has been evaluated on the OhioT1DM dataset.

| Metric | Result |
|---|---:|
| Forecast horizon | 30 minutes |
| Validation MAE | 20.57 mg/dL |
| RMSE | 29.67 mg/dL |
| Hypoglycemia direction accuracy | 97.1% |
| Clarke Error Grid Zones A+B | 93.7% |
| Clarke Error Grid Zone E | 0.03% |

These results reflect the current experimental evaluation and are not evidence of clinical validation.

## Additional Development

Beyond the forecasting pipeline, DiaBloom includes work on:
- Insulin-on-Board representation and its integration into glucose forecasting.
- Cross-dataset evaluation and feature behaviour.
- Patient-level prediction explanations using SHAP.
- Patient-level pattern analysis.
- Uncertainty estimation approaches for model predictions.

These components are part of ongoing experimentation.

## Application Architecture

| Layer | Technologies |
|---|---|
| Machine Learning | PyTorch, NumPy, Pandas, SHAP |
| Backend | FastAPI, Pydantic |
| Frontend | Next.js, Tailwind CSS, Recharts |
| Database | Supabase, PostgreSQL |
| AI Services | Groq API, Llama 3.1 8B Instant, Llama 4 Scout 17B |

## Project Structure

```text
diabloom/
├── src/
│   ├── dataset.py
│   ├── model.py
│   ├── explain.py
│   └── database.py
├── data/
│   └── raw/
├── models/
├── notebooks/
│   ├── iob_integration.ipynb
│   └── ohio_training.ipynb
├── results/
├── frontend/
└── main.py
```

## Running Locally

### Backend

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Environment Variables

Create a `.env` file with the required credentials:

```env
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
```

## Disclaimer

DiaBloom is an independent software development and machine learning project intended for educational and experimental purposes.

It is not a medical device and has not been clinically validated. Its predictions and risk alerts should not be used to make treatment decisions. Always follow guidance from qualified healthcare professionals and approved diabetes management devices.
