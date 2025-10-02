# FarmFusion API

A FastAPI-based machine learning API for agricultural disease detection, crop recommendation, and fertilizer recommendation.

## Features

- **Plant Disease Detection**: Detect diseases in potato, bell pepper, and wheat crops
- **Crop Recommendation**: Get crop recommendations based on soil and environmental conditions
- **Fertilizer Recommendation**: Get fertilizer recommendations based on soil nutrients and crop type
- **Multiple API Versions**: v1-v5 endpoints for different models

## API Endpoints

### Health Checks
- `GET /` - Root endpoint
- `GET /health` - Health check endpoint

### Disease Detection
- `POST /v1/predict` - Potato disease detection (upload image)
- `POST /v2/predict` - Bell pepper disease detection (upload image)
- `POST /v5/predict` - Wheat disease detection (upload image)

### Recommendations
- `POST /v3/predict` - Fertilizer recommendation (form data)
- `POST /v4/predict` - Crop recommendation (form data)

### Ping Endpoints
- `GET /v1/ping` - Potato model status
- `GET /v2/ping` - Bell pepper model status
- `GET /v3/ping` - Fertilizer model status
- `GET /v4/ping` - Crop model status
- `GET /v5/ping` - Wheat model status

## Project Structure

```
farmFusionAPI/
├── main.py              # Main FastAPI application
├── requirements.txt     # Python dependencies
├── render.yaml         # Render deployment configuration
├── README.md           # This file
├── .gitignore          # Git ignore rules
└── models/             # ML model files
    ├── model_1.keras      # Potato disease model
    ├── model_2.keras      # Bell pepper disease model
    ├── model_3.keras      # Crop recommendation model
    ├── model_4.keras      # Wheat disease model
    ├── scaler.joblib      # Fertilizer scaler
    ├── CropScaler.joblib  # Crop scaler
    └── xgboost_model.joblib # Fertilizer model
```

## Model Information

### Disease Detection Models
- **Potato**: Detects Early blight, Late blight, Healthy
- **Bell Pepper**: Detects Bacterial Spot, Healthy
- **Wheat**: Detects Brown Rust, Healthy, Loose Smut, Septoria, Yellow Rust

### Recommendation Models
- **Fertilizer**: XGBoost model recommending fertilizer types based on soil and crop
- **Crop**: Neural network recommending crops based on environmental conditions
