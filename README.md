# Predicting Tashu bike rentals in Daejeon

I live in Daejeon and use Tashu bikes often. This project predicts how many bikes people rent each hour in the whole city. It could help Tashu plan repairs and workers.

Full code: [Daejeon_Tashu.ipynb](Daejeon_Tashu.ipynb). Made with Python, pandas and scikit-learn.

## Result

| Method | Wrong by (rentals per hour) |
|---|---|
| Always the average | 510 |
| Same as yesterday | 284 |
| **My model (gradient boosting)** | **162** |

Tested on March - July 2024, months the model never saw.

## What I found

- The busiest hour is 6 pm. I thought it was 6 am, but that is one of the quietest hours.
- When it rains, there are 76% fewer rentals.
- Two columns I made helped the most: rentals at the same hour yesterday and last week. I made them because Tashu grows from year to year, and because each day of the week has different rental numbers. If I look at the same day last week, I get an approximate idea of how many rentals there will be, so the model can learn the pattern better.


## Limits
- The data has no stations, so the model can't say where to find a bike.
- The data only has the hours from 05:00 to 23:00. The night hours (00:00 - 04:00) are missing, so the model can't be used for them.
- The model uses the real weather of each hour. To predict tomorrow, it would need a weather forecast, and forecasts can be wrong.

## Data

[Daejeon Bike Sharing Dataset](https://www.kaggle.com/datasets/lnoahl/daejeon-bike-sharing-dataset) by INOAHI on Kaggle, August 2022 - July 2024. License: KOGL Type 1.
