[← Portfolio](https://github.com/rashadjafarov01)  /  09  /  Rolling backtest

# Demand forecasting

**Does weekly seasonality improve next-day forecasts?**

Same weekday had the lowest average error at 11.1 orders.

![Demand forecasting results](result.svg)



## Comparing the baselines

Each method forecasts the same final 56 days. On every date the forecast uses only earlier observations.

| Forecast input | Mean absolute error in orders |
| --- | ---: |
| Previous seven days, averaged | 23.07 |
| Yesterday | 20.73 |
| Same weekday one week ago | **11.11** |

Matching weekdays reduces average error by 46.4% relative to yesterday. The simulation includes a weekly cycle, so the result is sensitive to the way this series was generated. Before using the rule for staffing, repeat the backtest on actual orders and score holiday weeks separately.

## Method and limits

Simulated daily orders with trend, noise and weekly seasonality. Each forecast uses observations available before that day. The last 56 days form a rolling one-step test.

## Reproduce

Use Python 3.12 in a fresh virtual environment. From the cloned repository run

```sh
python -m pip install -r requirements.txt
python analysis.py
```

This regenerates the chart and finding.txt. The summary describes the default sample. This portfolio exercise was developed with AI assistance.

[Analysis](analysis.py) · [Chart code](common.py)
