# LSTM Time Series Forecasting

## 📌 Project Overview
This project focuses on forecasting future production values using historical monthly data. A Long Short-Term Memory (LSTM) neural network is used to capture time-based patterns such as trend and seasonality in the data.

The goal is to predict future production values while following proper time-series modeling practices.

---

## 🧠 Why LSTM?
Traditional regression models do not handle temporal dependencies well. LSTM networks are designed to learn from sequences and can remember long-term patterns, making them suitable for time-series forecasting problems.

---

## 📊 Dataset
- Monthly production data
- Time-indexed (dates are important)
- Single feature: Production value

---

## ⚙️ Methodology

### 1️⃣ Data Preparation
- Data is indexed by date
- No random splitting is used
- Data is split based on time order into training and testing sets

### 2️⃣ Scaling
- MinMaxScaler is used to scale data
- Helps LSTM train more efficiently
- Predictions are inverse-scaled to original values

### 3️⃣ Sequence Creation
- `TimeseriesGenerator` is used
- Converts time-series data into supervised learning format
- Uses a sliding window approach

### 4️⃣ Model Architecture
- LSTM layer with 100 units
- Dense output layer
- Loss function: Mean Squared Error (MSE)
- Optimizer: Adam

### 5️⃣ Training
- Model trained using time-series generator
- No data leakage
- Maintains temporal order

---

## 🔮 Future Forecasting
- Uses rolling (recursive) prediction strategy
- Each predicted value is fed back into the model
- Forecasts the next 12 months
- Future dates are generated and aligned with predictions

---

## 📈 Results
- The model captures overall trend and seasonality
- Forecast continues the historical pattern
- Minor fluctuations are expected due to recursive forecasting

---

## 🛠 Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras

---

## 🚀 Future Improvements
- Increase training data
- Hyperparameter tuning
- Use seasonal models (SARIMA / seasonal LSTM)
- Add validation data
- Compare results with classical forecasting models

---

## 📌 Notes
This project was built as a **beginner learning project** to understand time-series forecasting using deep learning and best practices.

---

## 👤 Author
**Sannidhya Pakrashi**


