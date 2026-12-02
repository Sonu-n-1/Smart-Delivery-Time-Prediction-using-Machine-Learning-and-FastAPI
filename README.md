# Smart Delivery Time Prediction using Machine Learning and FastAPI

## Project Overview

Smart Delivery Time Prediction is an intermediate-level Python, Machine Learning, and FastAPI project. It predicts the estimated delivery time of an order in minutes using delivery-related information such as distance, preparation time, traffic, weather, vehicle type, order hour, weekend status, and courier experience.

The project demonstrates how to train a regression model and expose its predictions through REST API endpoints.

> **Note:** The notebook creates a synthetic dataset for demonstration. Its evaluation results do not represent real-world delivery accuracy. For a production application, train and evaluate the model using historical delivery records.

## Features

- Generate a sample delivery dataset.
- Perform basic exploratory data analysis (EDA).
- Preprocess numerical and categorical features.
- Train a Random Forest Regression model.
- Evaluate the model using MAE, RMSE, and R².
- Save and load the trained model using Joblib.
- Build REST API endpoints using FastAPI.
- Predict delivery time for a single order.
- Predict delivery times for multiple orders in one request.
- Test API endpoints using Python Requests.
- Explore interactive API documentation through Swagger UI.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Random Forest Regressor
- FastAPI
- Pydantic
- Uvicorn
- Requests
- Joblib
- nest_asyncio

## Input Features

| Feature | Description |
|---|---|
| `distance_km` | Delivery distance in kilometres |
| `prep_time_min` | Estimated food/order preparation time in minutes |
| `traffic` | Traffic condition: Low, Medium, or High |
| `weather` | Weather condition: Clear, Rainy, or Stormy |
| `vehicle` | Delivery vehicle: Bike, Scooter, or Car |
| `order_hour` | Hour when the order was placed (0–23) |
| `is_weekend` | 1 for weekend, 0 for weekday |
| `courier_experience` | Courier experience in years |

**Target:** `delivery_time_min` — delivery time in minutes.

## Project Structure

```text
Smart-Delivery-Time-Prediction/
│
├── Smart_Delivery_Time_Prediction.ipynb
├── delivery_time_model.pkl
├── requirements.txt
└── README.md
```

The model file is generated when the notebook's model-saving cell is executed.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Smart-Delivery-Time-Prediction.git
cd Smart-Delivery-Time-Prediction
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Create and activate a virtual environment (recommended)

**Windows:**

```bash
python -m venv .venv
.venv\\Scripts\\activate
```

**macOS/Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open `Smart_Delivery_Time_Prediction.ipynb` and run the cells in order.

## Running the FastAPI Application

The notebook starts the FastAPI server inside a background thread on:

```text
http://127.0.0.1:8000
```

Keep the notebook kernel running while testing the API.

### Available Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API welcome message |
| GET | `/health` | Check API/model status |
| POST | `/predict-eta` | Predict delivery time for one order |
| POST | `/batch-predict` | Predict delivery times for multiple orders |

### Example request

Send a POST request to:

```text
http://127.0.0.1:8000/predict-eta
```

JSON body:

```json
{
  "distance_km": 7.5,
  "prep_time_min": 18,
  "traffic": "High",
  "weather": "Rainy",
  "vehicle": "Bike",
  "order_hour": 19,
  "is_weekend": 1,
  "courier_experience": 2.5
}
```

Example response shape:

```json
{
  "estimated_delivery_time": 65.42,
  "unit": "minutes"
}
```

The numeric prediction above is illustrative; the actual value is returned by the trained model.

## API Documentation

When the server is running, open:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

Use Swagger UI to try the endpoints interactively.

## Model Evaluation

The notebook evaluates the model using:

- **MAE (Mean Absolute Error):** Average absolute prediction error, measured in minutes.
- **RMSE (Root Mean Squared Error):** Gives larger errors more weight.
- **R² Score:** Measures how much of the target variation is explained by the model.

The actual scores are printed when the notebook is executed. Because the data is synthetic, these scores should only be treated as a demonstration of the workflow.

## Future Improvements

- Train on real historical delivery data.
- Add stronger input validation for allowed traffic, weather, and vehicle values.
- Compare additional regression models.
- Add automated tests for API endpoints.
- Add a frontend dashboard for entering delivery details and viewing predictions.
- Monitor prediction errors as new delivery data becomes available.

## Learning Outcomes

By completing this project, you will practise:

1. Creating and exploring a tabular dataset with Pandas.
2. Preparing numerical and categorical machine learning features.
3. Building a regression pipeline with Scikit-learn.
4. Evaluating a regression model.
5. Saving and loading a trained model with Joblib.
6. Creating REST API endpoints with FastAPI and Pydantic.
7. Sending and testing HTTP requests.


