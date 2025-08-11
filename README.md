# 📈 Bitcoin Price Movement Predictor

A **Machine Learning-based** system to predict short-term **Bitcoin (BTC)** price movements — whether the price will **go up 📈** or **go down 📉** in the **next hour/day**.  
This project uses **historical OHLCV data** (Open, High, Low, Close, Volume) and technical indicators such as **Moving Averages** and **RSI** to train a predictive model.  

---

## 🚀 Features
- ✅ **Real-time data fetching** from Binance (or other reliable crypto APIs)
- 📊 **Historical OHLCV data** processing
- ⚙️ **Technical indicators**:
  - Moving Averages (SMA, EMA)
  - Relative Strength Index (RSI)
  - Optional: MACD, Bollinger Bands
- 🤖 **ML Model** to classify short-term price direction (Up / Down)
- 📉 **Backtesting** for performance evaluation

---

## 📦 Tech Stack
- **Python 3.x**
- **Pandas**, **NumPy** – Data manipulation
- **TA-Lib** / **pandas-ta** – Technical indicators
- **Scikit-learn** / **TensorFlow** / **PyTorch** – Machine Learning
- **Matplotlib**, **Seaborn** – Visualization
- **Binance API** / **CCXT** – Data fetching


---

## 🔧 Installation & Setup

1. **Clone the repo**:
```bash
git clone https://github.com/yourusername/bitcoin-price-predictor.git
cd bitcoin-price-predictor

