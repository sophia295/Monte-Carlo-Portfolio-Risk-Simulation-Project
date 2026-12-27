# Monte Carlo Portfolio Risk Simulation

This is a Python project, written in R Markdown, that uses Monte Carlo simulation to estimate how much a portfolio of stocks and oil could lose over 10 trading days.

**[Read the full report (PDF)](monte_carlo_risk.pdf)**

- Uses real daily prices for Apple, JPMorgan, Coca-Cola, ExxonMobil and Brent oil, from December 2016 to December 2022
- Simulates 10,000 scenarios with correlated holdings, using Cholesky decomposition
- Calculates Value at Risk (VaR) and expected shortfall
- Backtests 1-day VaR on 500 days the model has not seen
- Compares normal, fat-tailed (Student t) and historical results
- Stress tests the March 2020 crash, and a rise in volatility and correlation

The £100,000 portfolio is made up but the prices are real.

## Main result

VaR depends heavily on the period used to estimate it. With 2020 included, the 1-day 99% VaR was exceeded 3 times in the backtest, when 5 were expected. Without 2020, it was exceeded 23 times.

## Data

- **Stocks:** the example S&P 500 dataset in [skfolio](https://github.com/skfolio/skfolio), an open-source Python library - meant for testing and examples.
- **Brent oil:** [US Energy Information Administration](https://www.eia.gov/dnav/pet/hist/RBRTEd.htm), from the [oil-prices](https://github.com/datasets/oil-prices) dataset.

