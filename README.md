# LSTM-Based Realized Volatility Forecasting

## 📌 Overview
This project applies **Long Short-Term Memory (LSTM) neural networks** to forecast realized volatility (RV5) of the S&P 500 index using high-frequency volatility data and macroeconomic indicators. The research evaluates data preprocessing, model building, and hyperparameter tuning strategies to enhance predictive accuracy【62†source】【64†source】.

---

## 📊 Key Findings
- **External variables**: VIX significantly improves model performance, while inflation-related rates add little or negative value【62†source】.  
- **Scaling methods**: MinMax scaling and log transformation outperform Standard scaling.  
- **Hyperparameter tuning**: Hyperband and Bayesian optimization reduced validation MSE to ~0.25–0.35.  
- **Final model**: Log-transformed Bayesian LSTM with VIX achieved the best balance (Train MSE: 0.675, Validation MSE: 0.375, Test MSE: 0.346).  
- **Huber loss**: Improved extreme volatility forecasting at the cost of slightly higher validation error【62†source】.  

---

## 🧪 Methods
1. **Data Preparation**  
   - Oxford-Man realized volatility indices (RV5).  
   - External variables: VIX, yield curve rates (DGS1, DGS10, DTB3, etc.).  
   - Handling missing data via linear interpolation.  
   - Log and MinMax transformations for skewness reduction and stability.  

2. **Modeling**  
   - Baseline: Single-layer LSTM.  
   - Hyperparameter tuning via **Keras Tuner (Hyperband & Bayesian Optimization)**.  
   - Parameters tuned: number of layers, units, activation, dropout, recurrent dropout, optimizer, learning rate, sequence length.  

3. **Evaluation Metrics**  
   - Mean Squared Error (MSE) across train, validation, and test sets.  
   - Out-of-sample evaluation during financial crisis periods.  

4. **Final Model Configuration**  
   - **Transformation**: Log  
   - **LSTM layers**: 3 (480 → 448 → 128 units)  
   - **Activation**: tanh  
   - **Dropout**: 0.0, recurrent dropout 0.1  
   - **Optimizer**: RMSprop (lr=0.001)  
   - **Sequence length**: 21 days  
   - **Variables**: RV5 + VIX【62†source】  

---

## 📂 Repository Structure
- **LSTM_Final_Model_with_HyperTuning.py** – Python script with preprocessing, hyperparameter tuning, training, and evaluation.  
- **LSTM_report.pdf** – Full project report with methodology, tuning results, and analysis.  

---

## ⚙️ Requirements
Install the following dependencies:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow keras keras-tuner plotly openpyxl
```

---

## 🚀 Usage
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/lstm-volatility-forecasting.git
   cd lstm-volatility-forecasting
   ```
2. Run the script:
   ```bash
   python LSTM_Final_Model_with_HyperTuning.py
   ```
3. Outputs include:  
   - Training/validation loss curves  
   - Forecast plots (train, validation, test)  
   - Best hyperparameters and final evaluation results  

---

## 📑 References
- Oxford-Man Institute of Quantitative Finance – Realized Volatility Dataset  
- Keras Tuner documentation  
- Research on volatility modeling with LSTMs【62†source】【64†source】  
