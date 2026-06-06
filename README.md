# Gold Price Predictor

> Machine learning model for predicting gold price trends using XGBoost and technical indicators.
> Built as part of B.Tech AI/ML coursework at CMR Institute of Technology.

---

## Overview

This project predicts short-term gold price movement direction using:

- XGBoost classifier trained on historical OHLCV data
- Technical indicators as features: RSI, MACD, Bollinger Bands, moving averages
- Flask API for serving predictions

## Model performance

| Model | Accuracy | Notes |
|---|---|---|
| XGBoost (primary) | ~72% | On 3-day forward prediction |
| LSTM | ~68% | Sequential model, longer training time |
| Baseline (random) | 50% | Reference |

*Note: Past performance does not predict future results. This is an academic project.*

---

## Project structure
gold-price-predictor/
├── data/
│   └── gold_prices.csv
├── notebooks/
│   ├── exploration.ipynb
│   └── lstm_model.ipynb
├── src/
│   ├── features.py
│   ├── model.py
│   └── predict.py
├── app.py
├── requirements.txt
└── README.md

## Quick start

```bash
git clone https://github.com/varshathg/gold-price-predictor
cd gold-price-predictor
pip install -r requirements.txt
python app.py
```

## Features used

- Simple and exponential moving averages (7, 14, 21 day)
- Relative Strength Index (RSI-14)
- MACD and signal line
- Bollinger Band width
- Volume change percentage

## Tech stack

Python · XGBoost · scikit-learn · pandas · numpy · Flask · Matplotlib

## Roadmap

- [ ] Add Streamlit dashboard for live visualization
- [ ] Incorporate news sentiment as a feature
- [ ] Deploy to Railway with public API endpoint

---

## Author

**Varshath Gannaram** · [GitHub](https://github.com/varshathg) · [nebulance.in](https://nebulance.in)


