# NASA Jet Engine RUL Prediction 
### Predictive Maintenance using Random Forest & Signal Processing


##  Project Overview
This project aims to predict the **Remaining Useful Life (RUL)** of turbofan engines using the famous NASA C-MAPSS dataset (FD001). By accurately forecasting when an engine will fail, we can transition from reactive to **Predictive Maintenance**, saving costs and increasing safety in aviation.

## Key Achievements
* **MAE: 8.26 cycles** (Mean Absolute Error)
* **RMSE: 12.52 cycles** (Root Mean Squared Error)
* **Techniques used:** Signal Smoothing (Rolling Mean), RUL Clipping (Piecewise Linear Target), Random Forest Regression.

---

## Data Engineering Process

To achieve high accuracy, I implemented a robust preprocessing pipeline:

### 1. Data Cleaning
* Removed constant sensors (s_1, s_5, s_10, etc.) that provided no predictive value.
* Calculated RUL for each engine based on its maximum cycle life.

### 2. Signal Smoothing
Applied a **Rolling Mean (Window=10)** to the sensor data. This filtered out high-frequency noise and helped the model focus on the long-term degradation trends of the engines.

### 3. RUL Clipping (Piecewise Linear Target)
The model uses a **Clip Value of 125**. This prevents the model from trying to predict exact RUL values during the "healthy" phase of the engine (where sensors are stable), allowing it to focus its precision on the critical "degradation" phase.



---

## Results & Visualization

The Random Forest model shows exceptional stability in predicting engine health. Below is a sample prediction for Engine Unit #100:



* **Red Line:** Model Prediction
* **Blue Line:** Clipped Target (125)
* **Gray Line:** Actual Linear RUL

---



## Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, XGBoost
* **Dataset:** NASA C-MAPSS (FD001)