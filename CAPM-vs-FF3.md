# Capital Asset Pricing Model (CAPM) and Fama-French Three-Factor Model (FF3) Comparison

## CAPM Methodology

The Capital Asset Pricing Model (CAPM) models the excess return of a portfolio using a single explanatory variable: the market excess return.

For each portfolio, Ordinary Least Squares (OLS) regression is performed as

$$
R_i - R_f = \alpha + \beta (R_m - R_f) + \varepsilon
$$

where

- $R_i$ : Portfolio return
- $R_f$ : Risk-free rate
- $R_m-R_f$ : Market excess return (Mkt-RF)
- $\alpha$ : Intercept
- $\beta$ : Market sensitivity
- $\varepsilon$ : Random error

For every portfolio, the following quantities are estimated: $\alpha$, $\beta$ and **Predicted returns**

The model is evaluated using

- Coefficient of Determination: $R^2 = 1- \frac{\sum (y-\hat y)^2}{\sum (y-\bar y)^2}$
- Root Mean Squared Error: $RMSE = \sqrt{\frac1n\sum (y-\hat y)^2}$
- Hit Rate: $Hit\ Rate = \frac{\text{Correct Direction Predictions}}{\text{Total Predictions}}\times100$
- Mean Actual Return: $\bar R = \frac1n\sum R_i$


# Fama-French Three-Factor Methodology

The Fama-French Three-Factor Model extends CAPM by introducing two additional explanatory variables that capture cross-sectional variation in returns.

The regression becomes

$$
R_i-R_f
=
\alpha
+
\beta_M(Mkt-RF)
+
\beta_S(SMB)
+
\beta_H(HML)
+
\varepsilon
$$

where

- $Mkt-RF$ : Market factor
- $SMB$ : Small Minus Big (Size factor)
- $HML$ : High Minus Low (Value factor)

The estimated parameters are: $\alpha$, $\beta_M$, $\beta_{SMB}$ and $\beta_{HML}$

The same validation metrics are used: $R^2$, RMSE, Hit Rate, Mean Actual Return and Portfolio Ranking


# **Model Comparison- CAPM vs FF3**

Both models are trained on the same portfolio returns and therefore produce nearly identical portfolio rankings. The highest-return portfolios remain

- SMALL HiBM
- ME2 BM5
- ME1 BM4
- ME3 BM5

The primary difference lies in how well each regression explains the observed returns.

| Metric | CAPM | FF3 |
|:------|------:|-----:|
| Best Daily $R^2$ | 0.906 | **0.914** |
| Best Weekly $R^2$ | 0.797 | **0.935** |
| Best Monthly $R^2$ | 0.916 | **0.952** |
| Best Daily RMSE | 0.333 | **0.319** |
| Best Weekly RMSE | 1.213 | **0.702** |
| Best Monthly RMSE | 1.522 | **1.411** |
| Best Daily Hit Rate | 87.93% | **88.34%** |
| Best Weekly Hit Rate | 84.80% | **91.23%** |
| Best Monthly Hit Rate | 92.08% | **93.58%** |

The additional predictors increase the amount of variance explained while simultaneously reducing prediction error.

## Why FF3 Performs Better

From a statistical perspective, CAPM is a **single-variable linear regression**, whereas FF3 is a **multiple linear regression** with three explanatory variables.

Let

$$
X_{CAPM}
=
[Mkt-RF]
$$

while

$$
X_{FF3}
=
[Mkt-RF,\ SMB,\ HML]
$$

Since the regression model has access to more informative predictors,

$$
\hat y
=
X\beta
$$

captures a larger portion of the variability in portfolio returns.

Consequently,

- Residual variance decreases - $Var(\varepsilon)\downarrow$
- Prediction error decreases - $RMSE\downarrow$
- Explained variance increases - $R^2 \uparrow$

The empirical results confirm this behavior across the Daily, Weekly, and Monthly datasets, where FF3 consistently achieves higher $R^2$, lower RMSE, and higher Hit Rate.

## **Conclusion**

Both CAPM and FF3 successfully model the relationship between portfolio returns and systematic risk factors using linear regression.

CAPM provides a simple one-factor model that captures market exposure through a single coefficient. FF3 extends this framework by incorporating two additional explanatory variables, allowing the regression to model more of the underlying variability in returns.

From a statistical perspective, FF3 consistently demonstrates superior performance by explaining a larger proportion of variance ($R^2$), reducing prediction error (RMSE), and improving directional prediction accuracy (Hit Rate). The results indicate that adding the SMB and HML factors increases the explanatory power of the regression without changing the underlying portfolio rankings.

Overall, the empirical analysis shows that the Fama-French Three-Factor Model provides a more expressive and statistically robust linear model than CAPM for explaining the returns of the Fama-French 25 portfolios.
