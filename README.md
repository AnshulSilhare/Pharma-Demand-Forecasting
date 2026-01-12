# 📉 Pharma Demand Forecasting: Statistical Model Selection

## Executive Summary
In pharmaceutical supply chains, a "one-size-fits-all" forecasting strategy leads to stockouts or expiry waste. This project analyzed historical demand patterns for a multi-product portfolio to determine the optimal forecasting engine for each SKU.

## 🔍 The Problem: Volatility vs. Stability
I segmented the product portfolio into two distinct behavioral categories:
1.  **High Volatility (Product A):** Extreme daily spikes and unpredictable drops.
2.  **Stable Demand (Product B):** Consistent volume with minor daily noise.

## 📊 Methodology & Solution

| Product Type | Statistical Method Selected | Why? |
| :--- | :--- | :--- |
| **Volatile (Product A)** | **Exponential Smoothing (Alpha = 0.5)** | A standard average would lag too far behind. A higher Alpha weights recent data heavily, allowing the model to "catch" demand surges instantly. |
| **Stable (Product B)** | **Moving Average (7-Day)** | A reactive model here would panic over small changes. The Moving Average filters out noise to provide a steady signal for procurement. |

## 📈 Visual Analysis
*Below: Analysis of Product A (Volatile). Note how the red forecast line closely tracks the blue demand spikes due to the high Alpha setting.*

![Forecast Chart](forecast-chart.png)

## 💡 Business Impact
- **Reduced Stockouts:** High-volatility products are now replenished faster due to the responsive model.
- **Inventory Reduction:** Stable products no longer carry "panic buffer" stock caused by over-reacting to noise.

## 📂 File Description
- `Forecasting_Model.xlsx`: The dataset and formulas used to calculate MAPE (Mean Absolute Percentage Error) and generate the forecasts.
