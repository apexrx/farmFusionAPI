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

## Local Development

### Prerequisites
- Python 3.11+
- pip

### Installation
```bash
# Clone the repository
git clone <your-repo-url>
cd farmFusionAPI

# Install dependencies
pip install -r requirements.txt

# Run the API
python main.py
```

The API will be available at `http://localhost:8000`

### API Documentation
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Deployment on Render

### Prerequisites
- GitHub account with your code repository
- Render account (free tier available)

### Deployment Steps

1. **Push your code to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Create a new Web Service on Render**
   - Go to [Render Dashboard](https://dashboard.render.com/)
   - Click "New" → "Web Service"
   - Connect your GitHub repository
   - Select the repository containing your FarmFusion API

3. **Configure the service**
   - **Name**: `farmfusion-api` (or your preferred name)
   - **Environment**: `Python 3`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`
   - **Instance Type**: Free (or paid for better performance)

4. **Deploy**
   - Click "Create Web Service"
   - Render will automatically build and deploy your application
   - The build process typically takes 5-10 minutes

5. **Access your API**
   - Once deployed, Render will provide a public URL like `https://your-app-name.onrender.com`
   - Test the endpoints:
     - `GET https://your-app-name.onrender.com/health`
     - `GET https://your-app-name.onrender.com/docs` (Swagger UI)

### Alternative: Using render.yaml

If you prefer infrastructure as code, the included `render.yaml` file will automatically configure your deployment:

1. Place `render.yaml` in your repository root
2. Connect your GitHub repository to Render
3. Render will automatically detect and use the configuration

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

## Usage Examples

### Disease Detection (Image Upload)
```python
import requests

url = "https://your-app-name.onrender.com/v1/predict"
files = {"file": open("potato_image.jpg", "rb")}
response = requests.post(url, files=files)
print(response.json())
```

### Fertilizer Recommendation (Form Data)
```python
import requests

url = "https://your-app-name.onrender.com/v3/predict"
data = {
    "soil": "Black",
    "nitrogen": 90,
    "phosphorus": 42,
    "potassium": 43,
    "pH": 6.5,
    "rainfall": 202.9,
    "temperature": 23.4,
    "crop": "Rice"
}
response = requests.post(url, data=data)
print(response.json())
```

## Environment Variables

For production deployment, you may want to set:
- `PORT`: Server port (automatically set by Render)
- `PYTHON_VERSION`: Python version (set in render.yaml)

## Troubleshooting

### Common Issues

1. **Build Failures**
   - Check that all model files are committed to Git
   - Verify `requirements.txt` includes all dependencies
   - Ensure Python version compatibility

2. **Memory Issues**
   - Large ML models may require paid Render plans
   - Consider model optimization or compression

3. **Startup Timeouts**
   - ML model loading can be slow on first startup
   - Render free tier has limitations on startup time

### Getting Help

- Check Render logs in the dashboard
- Verify all file paths are relative (not absolute)
- Ensure model files are accessible and not corrupted

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

[Add your license information here]