# 📈 Stock Price Prediction (2000–2021)

This project predicts the **next day’s closing stock price** of **HDFC Bank (NIFTY 50)** using different machine learning models.

---

## 🔍 Overview
- Uses real stock data from **2000–2021**
- Predicts next-day **Close** price
- Compares different regression models

---

## 🧠 Models Used
- Multiple Linear Regression  
- Random Forest Regression  
- Support Vector Regression (SVR)  
- Bayesian Ridge Regression  
- KNN Regression  

---

## 📊 Results

| Model | MAE | RMSE | R² Score | Accuracy (%) |
|-------|-----|------|-----------|---------------|
| Linear Regression | 21.83 | 56.08 | 0.9856 | **98.56%** |
| Random Forest | 24.93 | 58.11 | 0.9845 | 98.45% |
| SVR | 174.97 | 205.21 | 0.8071 | 80.71% |
| Bayesian Ridge | 22.12 | 56.18 | 0.9855 | 98.55% |
| KNN | 122.53 | 204.85 | 0.8077 | 80.77% |

✅ **Best models:** Linear Regression & Bayesian Ridge  

---

## 📈 Visualizations
- Actual vs Predicted Prices  
- Error Distribution  
- Random Forest Feature Importance  
- Stock Price Trend (2000–2021)

---

## ⚙️ Libraries Used
```python
pandas
numpy
matplotlib
seaborn
scikit-learn
```

---

## ▶️ How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
python stock_price_prediction.py
```

---

## ✍️ Author
**Tushar**  
🎓 Computer Science Student | AI & ML Enthusiast  
