
# Stock-Market-Prediction-Analysis
Backtesting of a Random Forest model that predicts next-day S&amp;P 500 direction using daily market data and 5–20 trading-day return predictors

ECON 3015A | Programming for Economics and Analytics | Cal Poly | Fall 2026

## Project Overview
Markets are very much volatile, changing constantly; this project seeks to be able to predict future outcomes of the market, to examine whether it will fall or rise. Traditionally, a model is trained on historical data and information to identify patterns and is later given validation data to test its predictive capabilities. The issue is that markets experience randomness and vary across time, which is why a model may lose usefulness when it comes to its predictive ability. For instance, a model that was trained on data from a historically stable economic period may no longer be useful during a period of economic instability, such as a recession or depression, and
vice versa. This project’s goal ultimately is to remain accurate and useful across time periods and various market events. Investors, analysts, asset managers, etc. have to make quick decisions, but often do so with high uncertainty of the outcome. A model that can reliably predict market outcomes for any time period can help in areas such as risk management, investment decisions, and other matters.

## Data and Methodology
Describe your data, computational method, and how your program addresses your research question.
The project uses fixed historical S&P 500 data from January 1990 to November 2026. Assumptions include knowledge of each day's Open, High, Low, and Close, Volume by the market close. Open refers to the opening price of the index. High refers to the highest price of the index during the day. Low refers to the lowest price of the index during the day. Close refers to the closing price of the index. Volume represents the trading volume. Tomorrow refers to the closing price of the index the next day. Target is a binary indicator of whether the market will rise the next day. The project does not assume that higher precision implies more profitable trading. In terms of computational approach, the project applies the forecasting and backtesting method observed using store demand data to historical S&P 500 data. The project uses a random forest classifier trained on the first 6000 trading days and trained/validated on the later blocks of trading days using Close, Volume, Open, High, Low as predictors. Predictors describing the percentage change in closing price over 5, 10, 15, and 20 days were added one by one to the model to determine how precision changes. The program directly tests whether historical price changes improve predictions of the S&P 500’s next-day direction. 

## My Contribution
Explain what you changed or added to the baseline analysis and why you made those decisions.
I chose to add predictors describing the percentage change in closing price over 5, 10, 15, and 20 trading days as opposed to raw S&P 500 price levels because raw price levels are more difficult to compare across time while percentage returns measure recent changes on a common scale. I calculated each return predictor with Close.pct_change() and added each return predictor to the original predictors one at a time. Additionally, I dropped the first 20 observations so that each model would use the same dates and results could be comparable. Lastly, I kept the original random forest settings and backtest the same as in the working analysis and validation. In implementing this extension, I found that the 10-day model produced the highest precision (0.554 compared to 0.535 for the baseline), but the small and inconsistent differences across models suggest that historical price information provides limited evidence of a reliable prediction strategy.

## Results

| Model | Precision | Predicted upward days |
|---|---:|---:|
| Baseline | 53.5% | 258 |
| Baseline + 5-day return | 51.9% | 266 |
| Baseline + 10-day return | 55.4% | 240 |
| Baseline + 15-day return | 53.2% | 235 |
| Baseline + 20-day return | 53.0% | 236 |

![Comparison of model results](results.png)

The common test sample contained 1,764 actual upward days, or 54.1% of all test dates. The baseline model achieved 53.5% precision, which was slightly below the 54.1% actual upward-day share. Adding the 5-day return reduced precision to 51.9% despite predicting the largest number of upward days, while the 15-day and 20-day returns also performed slightly below the baseline. The 10-day return model had the highest precision, 55.4%, and was the only model that exceeded both the baseline model and the actual upward-day-share benchmark. However, the results do not show a consistent pattern across the return models, so the 10-day improvement may reflect random variation rather than a dependable prediction strategy, suggesting that historical price information provides limited evidence.


## Conclusions and Limitations

The results are somewhat consistent with the random walk hypothesis and weak-form efficient market hypothesis, which suggest that historical price information may contain little information about next-day market direction/performance. The baseline model’s precision was 0.535, below the actual upward-day share of 0.541. Adding return predictors produced mixed results - the 5, 15, and 20-day returns lowered precision, while the 10-day return increased precision to 0.554. This small improvement in precision may imply that a 10-trading-day return contains limited short-term information, but it could also have resulted from random variation because several return models were tested and only one performed better. An important limitation to take note of is that precision measures only the proportion of predicted upward days that were actually upward, so it does not measure the size of gains, losses or missed upward days. Additionally, the 10-day model was selected after examining results from several models, so its performance should not be treated as evidence that the predictor will work in new market data. The analysis also relies only on historical S&P 500 price and volume information, which may not capture economic conditions, interest rates, news, or world events. Additional analysis could involve selecting the model using earlier data and then evaluating it on an untouched block of data, while reporting confidence intervals.


## Project Resources
- [Jupyter Notebook](https://github.com/AnugrahaChris/Stock-Market-Prediction-Analysis/blob/main/Stock_Market_Final_Analysis%20(1).ipynb)
- [Original Project](https://github.com/dataquestio/project-walkthroughs/blob/master/sp_500/market_prediction.ipynb)
- [Data Source](https://finance.yahoo.com/quote/%5EGSPC/history/?frequency=1d&guccounter=1)
- [Data Retrieval Library](https://ranaroussi.github.io/yfinance/)
  
This project was completed as part of ECON 3015A at California Polytechnic State University.
