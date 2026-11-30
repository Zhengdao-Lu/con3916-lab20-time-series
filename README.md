# con3916-lab20-time-series
Decomposing Economic Time Series
Objective
I explored trends, seasonal patterns, stationarity, and structural breaks in U.S. retail sales and real GDP.
Methodology
- I downloaded 322 months of retail sales data, without seasonal adjustment (RSXFSN), and quarterly real GDP data from 1990 (GDPC1).
- I used classical multiplicative decomposition to separate retail sales into trend, seasonal, and residual components.
- I applied STL to log retail sales, downweighting outliers.
- I ran ADF and KPSS tests on GDP levels and first differences.
- I used PELT from ruptures to detect breaks in quarterly GDP growth, with the rbf cost model and a penalty of 1.
- I completed seasonal_index() using pandas to rebuild the classical seasonal factors and compare December across two periods.
Key Findings
December had the highest seasonal factor at 1.1465, while February had the lowest at 0.8885. The STL residual standard deviation was 0.0236 on the log scale, compared with 0.0204 on the ratio scale for classical decomposition. These scales are approximately comparable for small deviations, and the methods use different observations at the sample endpoints.

The ADF and KPSS results classified GDP levels as non-stationary and first differences as stationary, supporting an I(1) interpretation for this sample.

PELT detected four breaks in quarterly GDP growth, dated 1991-04-01, 2000-01-01, 2020-01-01, and 2021-04-01. These dates roughly correspond to changes around recessions and the pandemic collapse and recovery.

My seasonal_index() function passed the notebook’s checks. December’s factor fell from 1.1637 in 2000–2009 to 1.1274 in 2015–2024, suggesting that its seasonal sales boost became smaller over time.
