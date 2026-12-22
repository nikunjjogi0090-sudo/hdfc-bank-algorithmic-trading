# HDFC Bank Algorithmic Trading & Predictive Analytics

## Project Overview

This project focuses on Algorithmic Trading and Predictive Analytics using historical stock market data of HDFC Bank. The main objective is to analyse stock price movements, identify trading opportunities, generate buy and sell signals, and evaluate the performance of an automated trading strategy.

Python is used for data preprocessing, technical analysis, strategy development, and performance evaluation.

## Dataset Information

The project uses historical daily stock market data of HDFC Bank.

The dataset includes:
- Date
- Opening Price
- Highest Price
- Lowest Price
- Closing Price
- Trading Volume
- VWAP (Volume Weighted Average Price)
- Previous Closing Price

The analysis uses the most recent three-year period available in the dataset.

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Google Colab

## Key Analytical Techniques

### 1. Moving Average Analysis

Calculates 5-day and 20-day moving averages to understand short-term and medium-term stock price trends.

### 2. Daily Returns

Calculates daily percentage changes in HDFC Bank's closing stock price to understand price movements.

### 3. Volatility Analysis

Uses a 20-day rolling standard deviation of daily returns to examine fluctuations in stock prices.

### 4. Algorithmic Trading Signals

Generates automated trading signals using the Moving Average Crossover strategy:

- **Buy Signal:** When the 5-day moving average crosses above the 20-day moving average.
- **Sell Signal:** When the 5-day moving average crosses below the 20-day moving average.
- **Hold Signal:** When no new crossover occurs.

### 5. Trading Strategy Performance

Compares two investment approaches:

- Buy and Hold Strategy
- Moving Average Crossover Strategy

Performance is evaluated using cumulative returns and maximum drawdown.

## Project Workflow

1. Import the required Python libraries.
2. Load and explore HDFC Bank historical stock data.
3. Clean and preprocess the dataset.
4. Select the latest three years of available data.
5. Calculate moving averages and daily returns.
6. Analyse stock market volatility.
7. Generate automated buy and sell signals.
8. Calculate trading strategy returns.
9. Visualize stock price trends and trading signals.
10. Compare Buy and Hold and Moving Average strategies.
11. Evaluate total returns and maximum drawdown.

## Project Objectives

- Analyse historical stock market movements of HDFC Bank.
- Understand technical indicators and moving averages.
- Develop a rule-based algorithmic trading strategy.
- Identify potential buying and selling opportunities.
- Compare trading strategy performance.
- Understand the application of Python in financial market analysis.

## Conclusion

This project demonstrates the practical application of Python in financial market analysis and algorithmic trading. The Moving Average Crossover strategy helps identify potential trading opportunities based on historical stock price trends.

By comparing the Moving Average strategy with the Buy and Hold approach, the project provides insights into trading performance, cumulative returns, and investment risk through maximum drawdown analysis.

**Disclaimer:** This project is developed for educational and academic purposes. Trading signals are based on historical data and do not guarantee future market performance.
