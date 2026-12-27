# Computational Finance in Python

A collection of Python implementations of quantitative methods, financial econometrics, derivatives pricing and risk management. The repository brings together practical applications developed through Jupyter notebooks, combining financial theory, statistical methods and computational techniques.

## Contents

The notebooks are organized into ten topic areas:

1. Financial Data Analysis
2. Financial Time Series Econometrics
3. Portfolio Optimization
4. Asset Pricing Models
5. Derivatives and Option Pricing
6. Monte Carlo Methods
7. Financial Risk Management
8. Volatility Modeling
9. Fixed Income and Interest Rates
10. Machine Learning in Finance

## Notebooks

### 1. Financial Data Analysis

[Open notebook](notebooks/01_financial_data_analysis/financial_data_analysis.ipynb)

Exploratory analysis of financial market data, including financial data acquisition and preparation, price series, returns, normalized performance and descriptive statistics.

![Normalized financial prices](assets/figures/normalized_prices.png)

### 2. Financial Time Series Econometrics

[Open notebook](notebooks/02_financial_time_series_econometrics/financial_time_series_econometrics.ipynb)

Time-series methods for financial data, including stationarity, dependence and econometric modeling.

### 3. Portfolio Optimization

[Open notebook](notebooks/03_portfolio_optimization/portfolio_optimization.ipynb)

Portfolio construction and optimization, including risk-return analysis and efficient frontiers.

![Efficient frontier](assets/figures/efficient_frontier.png)

### 4. Asset Pricing Models

[Open notebook](notebooks/04_asset_pricing/asset_pricing_models.ipynb)

Empirical asset pricing methods and factor-based analysis.

### 5. Derivatives and Option Pricing

[Open notebook](notebooks/05_derivatives/derivatives_option_pricing.ipynb)

Option pricing methods, implied volatility and derivatives valuation.

![Implied volatility surface](assets/figures/implied_volatility_surface.png)

### 6. Monte Carlo Methods

[Open notebook](notebooks/06_monte_carlo/monte_carlo_methods.ipynb)

Simulation methods and their applications in quantitative finance.

![Monte Carlo simulation paths](assets/figures/monte_carlo_paths.png)

### 7. Financial Risk Management

[Open notebook](notebooks/07_financial_risk_management/financial_risk_management.ipynb)

Quantitative approaches to financial risk measurement and management.

### 8. Volatility Modeling

[Open notebook](notebooks/08_volatility_modeling/volatility_modeling.ipynb)

Conditional volatility models and related financial econometrics.

![GARCH conditional volatility](assets/figures/garch_conditional_volatility.png)

### 9. Fixed Income and Interest Rates

[Open notebook](notebooks/09_fixed_income/fixed_income_interest_rates.ipynb)

Fixed-income analysis, interest rates and yield-curve scenarios.

![Yield curve scenarios](assets/figures/yield_curve_scenarios.png)

### 10. Machine Learning in Finance

[Open notebook](notebooks/10_machine_learning/machine_learning_in_finance.ipynb)

Machine-learning methods for financial data, including return regression, next-day market-direction classification, volatility-proxy forecasting and chronological out-of-sample evaluation.

![Permutation importance](assets/figures/permutation_importance.png)

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/capuanomassimo/computational-finance.git
cd computational-finance
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch JupyterLab:

```bash
jupyter lab
```

Open the notebooks in the `notebooks/` directory and run the cells in sequence. Some notebooks retrieve financial market data from external sources, so results may depend on data availability and retrieval dates.

## Author

**Massimo Capuano**  
PhD Student in Economics and Finance

- [Personal Website](https://massimocapuano.com/)
- [ResearchGate](https://www.researchgate.net/profile/Massimo-Capuano)
- [LinkedIn](https://it.linkedin.com/in/mascapuano)
- [Institutional Research Profile](https://publires.unicatt.it/en/persons/massimo-capuano/)
