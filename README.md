# Empirical Asset Pricing — CAPM and Fama-French Three-Factor Model

## What This Is

Two models, same 25 portfolios, one question: `how much of a portfolio's return can you explain with systematic risk factors?`

CAPM does it with one — the `market excess return`. The Fama-French Three-Factor Model `adds two more: a size factor (SMB) and a value factor (HML)`. I estimated both on the same data and compared them directly.

I also ran everything at three frequencies — daily, weekly, and monthly — mainly to check that the monthly results aren't some artifact of the sample. If the betas and rankings hold up at daily and weekly too, the model is telling you something real.

The core questions:

- How much of portfolio return variation does the market factor alone explain?
- Does adding size and value actually make a meaningful difference?
- Do betas and portfolio rankings stay stable across frequencies?
- What do the return series look like before any regression — stationary? fat-tailed? autocorrelated?

## Data

**Source:** [Kenneth R. French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

Two datasets:

1. **Fama-French factor data** — Mkt-RF, SMB, HML, and RF (all in percent)
2. **25 Portfolios formed on Size and Book-to-Market** — value-weighted, 5×5 grid

Both are used at daily, weekly, and monthly frequencies. Monthly is the main estimation sample; daily and weekly are for cross-checking.

One note: French's library doesn't publish a weekly portfolio file, so weekly portfolio returns are compounded from daily data, aligned to Wednesday to match the Wednesday week-end convention in the French weekly factor file.

### Factor columns

| Column | What it is |
|:--|:--|
| Mkt-RF | Market return minus the risk-free rate |
| SMB | Small Minus Big — small-cap return minus large-cap return |
| HML | High Minus Low — high book-to-market return minus low book-to-market return |
| RF | Risk-free rate (one-month T-bill) |

Example (monthly):

| Date | Mkt-RF | SMB | HML | RF |
|:--|--:|--:|--:|--:|
| 1926-07-01 | 2.89 | -2.55 | -2.39 | 0.22 |
| 1926-08-01 | 2.64 | -1.14 | 3.81 | 0.25 |
| 1926-09-01 | 0.38 | -1.36 | 0.05 | 0.23 |

### Portfolio columns

25 portfolios on a 5×5 grid of Size (ME) × Book-to-Market (BM). The corners are labelled directly — SMALL LoBM, SMALL HiBM, BIG LoBM, BIG HiBM — and the rest follow the ME1–ME5 / BM1–BM5 naming (ME1 = smallest, BM5 = highest book-to-market).

Example (monthly, first few columns):

| Date | SMALL LoBM | ME1 BM2 | ME1 BM3 | ME1 BM4 | SMALL HiBM | ME2 BM1 | ... | BIG HiBM |
|:--|--:|--:|--:|--:|--:|--:|:--:|--:|
| 1926-07-01 | 5.8276 | -1.7006 | 0.5118 | -2.1477 | 1.9583 | 1.2118 | ... | 0.5623 |
| 1926-08-01 | -2.0206 | -8.0282 | 1.3968 | 2.1483 | 8.5104 | 2.3620 | ... | 7.7576 |
| 1926-09-01 | -4.8291 | -2.6806 | -4.3417 | -3.2683 | 0.8586 | -2.6849 | ... | -2.4284 |


## Exploratory Data Analysis

Before any modelling, I looked at the raw series — time series, distributions, box plots, correlations, and a portfolio-level breakdown of average return and volatility. All of this was done at all three frequencies side by side, so any pattern in the monthly data could be checked against daily and weekly.

<p align="center">
  <img src="results/TimeSeriesPlot_Mkt-RF.png" width="800"/>
</p>

Market excess return (Mkt-RF) over time. Daily is the noisiest, monthly the smoothest — but all three pick up the same big market moves. That's a first sign of cross-frequency consistency.

<p align="center">
  <img src="results/TimeSeriesPlot_SMB.png" width="800"/>
</p>

SMB oscillates around zero at all three frequencies. Small caps don't reliably beat large caps every period — just on average over the long run.

<p align="center">
  <img src="results/TimeSeriesPlot_HML.png" width="800"/>
</p>

Same story for HML — bounces around zero, with some bigger spikes that show up more clearly in daily data.

<p align="center">
  <img src="results/TimeSeriesPlot_RF.png" width="800"/>
</p>

RF moves slowly and smoothly rather than jumping around. That's because it's a rate, not a market return.

<p align="center">
  <img src="results/CorrelationPlot_4Portfolio&Mkt-RF.png" width="800"/>
</p>

All four portfolios here move closely with Mkt-RF — which is exactly what you'd expect if market risk is the main common driver. That's the assumption CAPM is built on.

A few things worth noting:

- All three factors fluctuate around zero; RF doesn't — it trends slowly.
- Daily data is more volatile but tells the same story as weekly and monthly.
- The three factors have weak-to-moderate correlations with each other — mostly capturing different things.
- RF is essentially uncorrelated with everything else.


## Statistical and Financial Analysis

Next I ran formal checks on the return series to make sure linear regression is sensible here. Same three-frequency setup.

- Skewness and kurtosis
- Jarque-Bera normality tests
- ADF stationarity tests
- ACF/PACF plots for autocorrelation
- Rolling mean and volatility
- Annualized return, volatility, and Sharpe ratio across the 25 portfolios
- Risk-return plot
- Size and value effects — do smaller firms and high book-to-market stocks actually earn higher returns on average?

<p align="center">
  <img src="results/AveragePortfolio_Return.png" width="800"/>
</p>

Average return by portfolio. Small-cap and high book-to-market portfolios tend to sit at the top. That's the size and value premium visible in the raw data — and it's what motivates adding SMB and HML to the regression.

<p align="center">
  <img src="results/RiskReturnTradeoff_portfolios.png" width="800"/>
</p>

Annualized volatility vs. return. Mostly the expected positive relationship, though a few portfolios sit a bit above the trend line.

Key takeaways:

- The series are stationary — I can put them directly into a regression without differencing.
- Returns are fat-tailed and somewhat skewed. Not normal, which is typical for financial data.
- Autocorrelation in returns is weak — past returns don't predict future ones reliably.
- There's a clear size premium and a clear value premium, which is why FF3 adds those two factors.


## CAPM

For each of the 25 portfolios:

$$
R_i - R_f = \alpha + \beta (R_m - R_f) + \varepsilon
$$

Estimated with OLS on monthly data. Then rerun at daily and weekly to check whether betas and rankings hold up.

<p align="center">
  <img src="results/CAPM_ActualVSPredicted-Example.png" width="800"/>
</p>

Actual vs. predicted excess return for an example portfolio. The market factor tracks the actual return reasonably well. The gaps are what CAPM leaves unexplained.

<p align="center">
  <img src="results/CAPM_Verification_Ranking_Mean_Actual_Return.png" width="800"/>
</p>

Portfolio rankings by mean return, all three frequencies. The same portfolios come out on top regardless — which is exactly what cross-frequency validation is checking for.

**Monthly CAPM — sample results:**

| Portfolio | R² | Beta | Mean Return (%) | RMSE | Hit Rate (%) |
|:--|--:|--:|--:|--:|--:|
| SMALL HiBM | 0.622 | 1.357 | 1.346 | 5.611 | 84.65 |
| ME2 BM5 | 0.711 | 1.372 | 1.239 | 4.646 | 85.90 |
| ME5 BM2 | 0.916 | 0.945 | 0.656 | 1.522 | 92.08 |
| SMALL LoBM | 0.512 | 1.602 | 0.582 | 8.297 | 80.82 |

Hit rates sit between 80–92%, and R² ranges from about 0.51 to 0.92 — quite a spread. SMALL LoBM is consistently the weakest fit. These patterns show up at all three frequencies, so it's not a monthly quirk.

## Fama-French Three-Factor Model

Same setup, two extra regressors:

$$
R_i - R_f = \alpha + \beta_M (Mkt\text{-}RF) + \beta_S (SMB) + \beta_H (HML) + \varepsilon
$$

<p align="center">
  <img src="results/FF3_ActualVSPredicted-Example.png" width="800"/>
</p>

Actual vs. predicted for the same example portfolio. The fit is noticeably tighter — the two lines track each other more closely than in the CAPM version.

<p align="center">
  <img src="results/FF3_Verification_Ranking_Mean_Actual_Return.png" width="800"/>
</p>

Portfolio rankings still hold across frequencies. Adding SMB and HML improves fit, but doesn't reshuffle which portfolios rank highest.

**Monthly FF3 — sample results:**

| Portfolio | R² | β Mkt | β SMB | β HML | Mean Return (%) | RMSE | Hit Rate (%) |
|:--|--:|--:|--:|--:|--:|--:|--:|
| SMALL HiBM | 0.929 | 0.981 | 1.286 | 0.888 | 1.346 | 2.437 | 91.91 |
| ME2 BM5 | 0.952 | 1.064 | 0.927 | 0.885 | 1.239 | 1.891 | 93.58 |
| ME5 BM2 | 0.927 | 0.977 | -0.190 | 0.027 | 0.656 | 1.411 | 91.91 |
| SMALL LoBM | 0.663 | 1.272 | 1.473 | 0.348 | 0.582 | 6.891 | 86.32 |

R² is up and RMSE is down for every portfolio compared to CAPM. SMALL LoBM is still the weakest, but even there R² goes from 0.512 to 0.663. The same improvement holds at daily and weekly too.

## CAPM vs. FF3

Both models rank portfolios roughly the same way. Top of the list — SMALL HiBM, ME2 BM5, ME1 BM4, ME3 BM5 — in both cases. What changes is how well the regression fits.

| Metric | CAPM | FF3 |
|:------|------:|-----:|
| Best Daily R² | 0.906 | 0.914 |
| Best Weekly R² | 0.797 | 0.935 |
| Best Monthly R² | 0.916 | 0.952 |
| Best Daily RMSE | 0.333 | 0.319 |
| Best Weekly RMSE | 1.213 | 0.702 |
| Best Monthly RMSE | 1.522 | 1.411 |
| Best Daily Hit Rate | 87.93% | 88.34% |
| Best Weekly Hit Rate | 84.80% | 91.23% |
| Best Monthly Hit Rate | 92.08% | 93.58% |

FF3 wins on every metric at every frequency. The gain is biggest for weekly data — R² goes from 0.797 to 0.935. Daily shows the smallest improvement because CAPM was already doing most of the work there.

Mechanically, this makes sense: FF3 is just multiple regression with three predictors instead of one. More relevant predictors → lower residual variance → higher R², lower RMSE. What makes the result interesting is that SMB and HML aren't arbitrary additions — the exploratory analysis showed real size and value premiums in the raw data before any regression was run.

## Conclusion

CAPM is a reasonable starting point but leaves a lot unexplained, especially for small-cap and value portfolios. FF3 closes most of that gap by adding the size and value factors.

The cross-frequency checks give some confidence that this isn't just a monthly sample thing. Betas, R², and rankings all hold up at daily and weekly frequency, which is a decent sanity check before drawing conclusions from any single regression.

---

## Files

| File | What it does |
|:--|:--|
| `01_DataProcessing.ipynb` | Load raw French files, parse dates, handle missing values, export CSVs |
| `02_ExploratoryDataAnalysis.ipynb` | Time series, distributions, correlations, portfolio-level EDA |
| `03_StatisticalAndFinancial-DataAnalysis.ipynb` | Stationarity, normality, autocorrelation, rolling stats, size and value effects |
| `04_CapitalAssetPricingModel(CAPM).ipynb` | CAPM estimation and cross-frequency validation |
| `05_FamaFrench-ThreeFactorModel(FF3).ipynb` | FF3 estimation and cross-frequency validation |
| `CAPM-vs-FF3.md` | Side-by-side methodology and metric comparison |
| `data/` | Processed CSVs |
| `results/` | Output plots |