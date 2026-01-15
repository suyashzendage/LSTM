# LSTM
# Stock Price Prediction using LSTM

End-to-end **LSTM time-series forecasting project** using a **real Kaggle dataset**, implemented in **Python**

## Project Roadmap

Kaggle Dataset
      ↓
Load & Select Required Columns
      ↓
Data Visualization
      ↓
Data Scaling (MinMaxScaler)
      ↓
Sequence Creation (60 Days Window)
      ↓
Train-Test Split
      ↓
LSTM Model Building
      ↓
Model Training
      ↓
Model Evaluation
      ↓
Model Saving (.h5)
      ↓
Model Loading
      ↓
Real-Time Future Prediction


---

## Dataset
- Source: Kaggle  
- Dataset: NIFTY 50 Stock Market Data  
- Feature Used: `Close` Price  
- Data Type: Time-Series

---

## Technologies Used
- Python
- Pandas, NumPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- Google Colab

---

## Model Details
- LSTM (50 units) × 2 layers
- Dropout for regularization
- Dense output layer
- Optimizer: Adam
- Loss: Mean Squared Error

---

## Model Saving
- Trained model saved as `lstm_stock_model.h5`
- Model loaded later for prediction without retraining

---

## Concepts Applied
- Time-Series Forecasting
- LSTM Networks
- Data Normalization
- Sequence Modeling
- Rolling Window Prediction
- Model Persistence

