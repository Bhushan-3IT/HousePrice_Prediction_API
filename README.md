# 🏡 House Price Prediction API

An ML-powered REST API that estimates house prices using property and neighborhood characteristics. Built with **Python, Scikit-learn, and FastAPI**, this project demonstrates how machine learning can support data-driven property valuation and real estate decision-making.

## 🚀 Project Overview

Estimating property prices accurately is an important challenge in the real estate industry. Property dealers, buyers, and investors need data-driven insights to understand property values and make informed decisions.

This project uses a Machine Learning model to predict estimated house prices based on features such as median income, house age, number of rooms, population, and geographical location.

The trained model is integrated with FastAPI, allowing users and other applications to access predictions through REST API endpoints.

## ✨ Key Features

- **House Price Prediction:** Estimate property prices using trained ML models.
- **REST API:** Access predictions through FastAPI endpoints.
- **Input Validation:** Validate incoming property data using Pydantic.
- **CSV Batch Prediction:** Upload a CSV containing multiple properties and receive predicted prices.
- **Health Check:** Check API status and model information.
- **Interactive API Documentation:** Explore and test endpoints using Swagger UI.

## 🧠 Machine Learning Workflow

1. **Dataset:** California Housing Dataset.
2. **Data Processing:** Load and organize housing features using Pandas.
3. **Model Training:** Train a Random Forest Regressor.
4. **Model Evaluation:** Evaluate performance using Mean Absolute Error (MAE) and R² score.
5. **Model Serialization:** Save the trained model and feature names using Joblib.
6. **API Integration:** Load the saved model into FastAPI for real-time predictions.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data processing |
| Scikit-learn | Machine Learning |
| Random Forest | Regression model |
| FastAPI | REST API development |
| Pydantic | Request validation |
| Joblib | Model serialization |
| Uvicorn | ASGI server |

## 📂 Project Structure

```text
HousePrice_Prediction_API/
│
├── main.py                 # FastAPI application
├── train.py                # Model training
├── explore.py              # Dataset exploration
│
├── house_model.joblib      # Trained ML model
├── house_features.joblib   # Model feature names
│
├── test_houses.csv         # Sample input data
├── predictions.csv         # Prediction output
│
├── screenshots/            # Project screenshots
│
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Bhushan-3IT/HousePrice_Prediction_API.git

cd HousePrice_Prediction_API
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate it:

Windows:
```bash
venv\Scripts\activate
```

Linux / macOS:
```bash
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install fastapi uvicorn pandas scikit-learn joblib python-multipart
```

**4. Train the Machine Learning model**

```bash
python train.py
```

This generates the trained model and feature files.

**5. Start the FastAPI server**

```bash
uvicorn main:app --reload
```

**6. Open API documentation**

Visit:

http://127.0.0.1:8000/docs

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API welcome message |
| GET | `/health` | Check API and model status |
| POST | `/predict` | Predict the price of an individual house |
| POST | `/predict_file` | Upload CSV for batch predictions |

### 1. Individual House Prediction

**Endpoint:** `POST /predict`

Example request:

```json
{
  "MedInc": 8.5,
  "HouseAge": 25,
  "AveRooms": 6.2,
  "AveBedrms": 1.1,
  "Population": 800,
  "AveOccup": 2.5,
  "Latitude": 34.05,
  "Longitude": -118.25
}
```

The API returns an estimated price in USD.

### 2. Batch House Prediction

**Endpoint:** `POST /predict_file`

Upload a CSV file containing the required housing features.

The API processes the records and returns a downloadable CSV containing the original data and predicted prices.

Required CSV columns:

```text
MedInc
HouseAge
AveRooms
AveBedrms
Population
AveOccup
Latitude
Longitude
```

## 📸 Project Screenshots

### API Documentation
<!-- Add your Swagger UI screenshot here -->
<img width="1892" height="857" alt="image" src="https://github.com/user-attachments/assets/84f6ec2e-26af-4168-88c4-53caf5d7f115" />


### House Price Prediction
<!-- Add your prediction response screenshot here -->
<img width="1762" height="738" alt="image" src="https://github.com/user-attachments/assets/ae8fdf47-7782-465e-bcbb-168ed79ce8c0" />
<img width="1660" height="690" alt="image" src="https://github.com/user-attachments/assets/49504be8-c85b-41d1-981f-78df340bc7ef" />



### Batch CSV Prediction
<!-- Add your CSV prediction screenshot here -->
<img width="1712" height="647" alt="image" src="https://github.com/user-attachments/assets/ccd7fdbd-7cfa-4a63-9033-a75e61adfd5f" />
<img width="1741" height="750" alt="image" src="https://github.com/user-attachments/assets/804256e2-41b2-4e93-8c88-26657e8f3086" />



## 💼 Real-World Applications

This project demonstrates how machine learning-based price estimation can support:

- **Real Estate Agencies:** Provide preliminary property price estimates.
- **Property Buyers:** Understand estimated property values before making purchasing decisions.
- **Property Investors:** Explore price patterns using property and neighborhood characteristics.
- **Real Estate Platforms:** Integrate price prediction capabilities into existing applications.

## ⚠️ Limitations

- The model currently uses the California Housing dataset.
- Predictions are based on the features available in the training dataset.
- Results are estimates, not guaranteed market prices or professional property valuations.
- The model is a prototype and requires relevant local property data and further validation before commercial deployment.

## 🔮 Future Improvements

- Train the model using real-world Indian real estate datasets.
- Add a user-friendly frontend for property price estimation.
- Deploy the API to a cloud platform.
- Experiment with additional regression algorithms.
- Improve prediction accuracy through hyperparameter tuning.
- Integrate location-specific property market information.

## 👨‍💻 Author

**Bhushan**

B.Tech Information Technology Student

GitHub: [@Bhushan-3IT](https://github.com/Bhushan-3IT)

---

⭐ If you find this project interesting, consider giving the repository a star!
