# RUL Prediction using LSTM

Predict aircraft engine **Remaining Useful Life (RUL)** from multivariate time-series sensor data using an **LSTM model** for predictive maintenance.  
The model learns degradation patterns from engine sensor data and estimates how many cycles an engine can operate before failure.

## Dataset
NASA **C-MAPSS Turbofan Engine Degradation Simulation Dataset (FD001)**

The dataset contains engine operational settings, multiple sensor measurements, and time cycles until failure.

Files used:
- train_FD001.csv
- test_FD001.csv
- RUL_FD001.csv

## Approach
- Data preprocessing and RUL calculation  
- Removal of constant sensor features  
- Feature scaling using **StandardScaler**  
- Sequence generation (window size = 50 cycles)  
- LSTM model training with early stopping  

## Results
- **RMSE:** 14.05  
- **MAE:** 10.43  

The model predicts engine remaining life with an average error of about **10 cycles**.

## Technologies
Python • TensorFlow/Keras • NumPy • Pandas • Scikit-learn • Matplotlib
