# Industrial Machine Failure Prediction using Deep Learning

## Project Overview

This project implements a **predictive maintenance system** that predicts the **Remaining Useful Life (RUL)** of industrial machines using sensor data. Predicting machine failure in advance helps industries reduce unexpected downtime, improve operational efficiency, and lower maintenance costs.

The model is trained using the **NASA Turbofan Engine Degradation Simulation Dataset** developed by **NASA**, which simulates turbofan engine degradation over time.

The project applies **time-series deep learning models (LSTM and GRU)** to predict machine failure based on multiple sensor readings.

---

## Problem Statement

Industrial machines generate large volumes of sensor data during operation. Over time, machines degrade and eventually fail. The goal of this project is to:

* Analyze sensor data from engines
* Predict the **Remaining Useful Life (RUL)** of machines
* Trigger **maintenance alerts before failure occurs**

This approach enables **predictive maintenance**, which is widely used in modern industrial systems.

---

## Dataset

The dataset used in this project is the **NASA Turbofan Engine Degradation Simulation Dataset**.

### Dataset Characteristics

* Simulated turbofan engine degradation data
* Multiple engines operating under different conditions
* Each engine contains multiple **sensor measurements**
* Data recorded over **multiple operational cycles**

### Key Features

* Engine ID
* Cycle number
* Operational settings
* 21 sensor readings

The objective is to predict **Remaining Useful Life (RUL)** for each engine.

---

## Project Pipeline

```
Sensor Data
      ↓
Data Cleaning
      ↓
Feature Scaling
      ↓
Sequence Creation
      ↓
LSTM Model
      ↓
GRU Model
      ↓
RUL Prediction
      ↓
Model Evaluation
      ↓
Model Comparison
      ↓
Maintenance Alert System
      ↓
Failure Prediction Visualization
```

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* TensorFlow / Keras

---

## Machine Learning Models

### LSTM (Long Short-Term Memory)

LSTM is a recurrent neural network designed for **time-series prediction**. It captures long-term dependencies in sequential sensor data.

### GRU (Gated Recurrent Unit)

GRU is a simplified variant of LSTM that uses fewer parameters and trains faster while still maintaining strong predictive performance.

Both models were trained and evaluated to determine the best performance for predicting RUL.

---

## Model Evaluation

Model performance was evaluated using:

* RMSE (Root Mean Squared Error)
* MAE (Mean Absolute Error)
* R² Score

### Example Model Comparison

| Model | RMSE |
| ----- | ---- |
| LSTM  | 18.2 |
| GRU   | 17.6 |

*(Values may vary depending on training)*

---

## Maintenance Alert System

The predicted Remaining Useful Life is used to generate maintenance alerts.

Example logic:

* **RUL < 20 cycles** → Immediate maintenance required
* **RUL < 50 cycles** → Schedule maintenance
* **RUL ≥ 50 cycles** → Machine operating normally

This mimics a **real predictive maintenance system used in industry**.

---

## Visualization

The project includes visualizations for:

* Sensor correlation analysis
* Engine degradation trends
* Predicted vs actual Remaining Useful Life

These visualizations help interpret model performance and understand machine behavior.

---

## Industrial Applications

Predictive maintenance systems like this are used in:

* Manufacturing industries
* Aerospace engineering
* Power plants
* Automotive production
* Industrial automation systems

Benefits include:

* Reduced machine downtime
* Lower maintenance costs
* Improved safety
* Better operational planning

---

## Future Improvements

Possible improvements for this project include:

* Attention-based LSTM models
* Real-time predictive maintenance systems
* Integration with IoT sensor networks
* Deployment as a web application

---

## Author

Undergraduate student working on **AI for industrial predictive maintenance**.

---
