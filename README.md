# JPMC-Natural-Gas-Modeling


# Natural Gas Price Forecasting & Storage Contract Valuation

This repository includes two end-to-end projects focused on energy price modeling and commercial contract valuation.

## 📁 Contents

### 1️⃣ Natural Gas Price Estimation & Forecasting
- Monthly spot price data (Oct 2020 – Sep 2024)
- Seasonality and linear trend modeling
- Extrapolation for next 12 months
- Python function: `estimate_price(date)` to predict gas prices on any date

### 2️⃣ Natural Gas Storage Contract Valuation
- Business use case: buy gas in summer, sell in winter
- Inputs: injection/withdrawal dates, storage cost, gas price function
- Python function: `price_gas_storage_contract(...)` for net contract value

## 📈 Tools & Techniques
- Time-series analysis
- Linear regression + seasonal decomposition
- Business rule-based financial modeling

## 🧑‍💼 Use Cases
- Energy trading desks
- Quantitative modeling in commodities
- Automated deal pricing

---
