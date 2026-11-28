# equity-market-analytics
Financial Market Data Analysis and Portfolio Risk Assessment using Python

Equity Market Analytics & Portfolio Risk Assessment

Project Overview

This project focuses on financial market data analysis, stock performance evaluation, portfolio optimization, and quantitative risk assessment using Python.

The objective is to analyze historical stock market data, identify statistical relationships between financial assets, construct optimized investment portfolios, and evaluate their performance using quantitative financial metrics.

The project demonstrates practical applications of Python in financial analytics, statistical modeling, data processing, and investment research.

## Project Presentation

A comprehensive presentation of the project, including financial data analysis, stock performance evaluation, portfolio optimization, quantitative risk assessment, and key findings.

[![View Presentation](https://img.shields.io/badge/View-Presentation-blue?style=for-the-badge&logo=adobeacrobatreader)](presentation/project_presentation.pdf)

[![Download PDF](https://img.shields.io/badge/Download-PDF-red?style=for-the-badge&logo=adobeacrobatreader)](https://github.com/DataScienceAnalyticsEngineering/equity-market-analytics/raw/refs/heads/main/presentation/project_presentation.pdf)

Assets Analyzed

The analysis covers four publicly traded companies:

* AAPL – Apple Inc.
* MSFT – Microsoft Corporation
* NVDA – NVIDIA Corporation
* TSLA – Tesla, Inc.

Technologies & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* yfinance
* Google Colab

Key Analytical Components

1. Financial Data Analysis

* Historical stock price analysis
* Daily returns calculation
* Cumulative performance evaluation
* Annualized returns
* Annualized volatility

2. Statistical Analysis

* Correlation matrix
* Relationships between individual assets
* Comparative risk and return analysis
### Stock Correlation Matrix

The correlation matrix illustrates the statistical relationships
between the selected stocks and provides insights into portfolio
diversification and asset dependency.

![Stock Correlation Matrix](images/correlation_matrix.PNG)

3. Portfolio Optimization

* Portfolio weight optimization
* Risk-return evaluation
* Sharpe Ratio calculation
* Comparison of optimized and diversified portfolios
### Portfolio Risk vs. Return Comparison

This visualization compares the risk-return profiles
of two portfolio allocation strategies.

![Portfolio Optimization](images/portfolio_optimization.png)
### Portfolio Asset Allocation Comparison

This visualization compares the asset allocation
of the optimized and diversified portfolios.

It illustrates the differences in capital distribution
across the four selected stocks.

![Portfolio Allocation](images/portfolio_allocation.png)

4. Risk Management

* Maximum Drawdown
* Value at Risk (VaR)
* Conditional Value at Risk (CVaR)
* Portfolio volatility assessment

### Portfolio Risk Metrics Comparison

This visualization compares the downside risk
characteristics of the optimized and diversified portfolios.

The analysis includes Maximum Drawdown, Value at Risk (VaR),
and Conditional Value at Risk (CVaR).

![Portfolio Risk Analysis](images/portfolio_risk_analysis.png)

Key Results

Individual Stock Performance

Asset	Total Return	Annualized Return	Annualized Volatility
AAPL	+28.14%	+28.02%	24.95%
MSFT	+3.06%	+8.72%	34.09%
NVDA	-17.47%	-6.29%	52.46%
TSLA	-11.09%	-0.64%	47.13%

Portfolio Performance Comparison

Metric	Portfolio V1	Portfolio V2
Expected Annual Return	23.54%	19.33%
Annualized Risk	26.06%	25.06%
Sharpe Ratio	0.903	0.772
Maximum Drawdown	-30.97%	-29.17%
VaR (95%)	-2.37%	-2.30%
CVaR (95%)	-3.65%	-3.38%

Portfolio Optimization Results

Portfolio V1 – Optimized Allocation

* AAPL: 81.96%
* MSFT: 15.94%
* NVDA: 2.09%
* TSLA: 0.00%

Portfolio V2 – Diversified Allocation

* AAPL: 40.00%
* MSFT: 40.00%
* NVDA: 10.49%
* TSLA: 9.51%

Individual Stock Performance

Asset	Total Performance
AAPL	+28.14%
MSFT	+3.06%
NVDA	-17.47%
TSLA	-11.09%
### Stock Price Performance

![Stock Price Performance](images/performance_comparison.PNG)

Key Findings

* AAPL demonstrated the strongest performance among the analyzed assets.
* Portfolio V1 achieved a higher expected return and Sharpe Ratio.
* Portfolio V2 provided slightly lower volatility and reduced downside risk.
* Diversification influenced the overall risk-return profile of the portfolios.
* Quantitative risk metrics provided additional insight beyond traditional return analysis.

Project Structure

equity-market-analytics/
│
├── README.md
│
├── notebooks/
│   └── equity_market_analytics.ipynb
│
├── images/
│
└── requirements.txt

Project Objectives & Skills Demonstrated

This project demonstrates practical experience in:

* Financial data analysis
* Quantitative investment research
* Python programming
* Data processing and statistical analysis
* Portfolio optimization
* Financial risk assessment
* Data visualization
* Analytical problem-solving

Conclusion

The project illustrates how programming, statistical methods, and quantitative analysis can be applied to financial markets.

It provides a practical foundation for further development in Financial Data Analytics, Investment Research, Quantitative Analysis, and Data Science.

⸻

Disclaimer: This project is intended for educational and analytical purposes only. It does not constitute investment advice or a recommendation to buy or sell financial instruments.
