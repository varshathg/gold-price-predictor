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
