# Out-of-sample performance summary: oil price forecasting

**Test design.** Models were estimated only on data up to 2024-12-31 and then applied day by day from 2025-01-02 to 2026-12-01 (490 forecast dates), with no refitting. Forecasts are expected cumulative log returns, converted to prices. Benchmarks: no change (random walk), historical mean, direct AR. RMSE vs no change below 1 means better than the no-change forecast; DM p is the Diebold-Mariano p-value against no change (HAC, h-1 lags); band coverage is the share of outcomes inside the model's +-1 sd band (68% if well calibrated). Window and weight choices come from the notebooks' own 2022-2023 validation; some design decisions were made after seeing later data, so the test is clean for estimation but not pristine.

## Accuracy by horizon

| Series | Model | Type | Test period | RMSE vs no change h=1 | MAPE % h=1 | Direction % h=1 | DM p h=1 | Band coverage % h=1 | F1 up h=1 | Forecast dates h=1 | RMSE vs no change h=5 | MAPE % h=5 | Direction % h=5 | DM p h=5 | Band coverage % h=5 | F1 up h=5 | RMSE vs no change h=20 | MAPE % h=20 | Direction % h=20 | DM p h=20 | Band coverage % h=20 | F1 up h=20 | RMSE vs no change h=60 | MAPE % h=60 | Direction % h=60 | DM p h=60 | Band coverage % h=60 | F1 up h=60 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Brent futures | No change | benchmark | 2025-01-02 to 2026-12-01 | 1.000 | 2.05 |  |  |  |  | 489 | 1.000 | 4.62 |  |  |  |  | 1.000 | 8.86 |  |  |  |  | 1.000 | 15.56 |  |  |  |  |
| Brent futures | Regime LASSO | model | 2025-01-02 to 2026-12-01 | 1.000 | 2.05 |  | 1.00 | 75 |  | 489 | 0.999 | 4.61 | 51 | 0.29 | 75 | 0.08 | 1.000 | 8.86 |  | 1.00 | 78 |  | 1.000 | 15.56 |  | 1.00 | 78 |  |
| Brent futures | XGBoost | model | 2025-01-02 to 2026-12-01 | 1.000 | 2.05 | 49 | 0.46 | 75 | 0.55 | 489 | 1.001 | 4.62 | 48 | 0.03 | 75 | 0.55 | 1.001 | 8.87 | 46 | 0.15 | 78 | 0.54 | 0.999 | 15.56 | 60 | 0.84 | 79 | 0.67 |
| Brent futures | ARMA-GARCH | model | 2025-01-02 to 2026-12-01 | 0.999 | 2.04 | 52 | 0.63 | 71 | 0.53 | 489 | 1.000 | 4.62 | 48 | 0.60 | 71 | 0.47 | 1.000 | 8.86 | 52 | 0.87 | 69 | 0.51 | 1.000 | 15.56 | 52 | 0.47 | 72 | 0.51 |
| Brent futures | MS-AR | model | 2025-01-02 to 2026-12-01 | 1.001 | 2.05 | 48 | 0.64 | 76 | 0.55 | 489 | 1.004 | 4.63 | 49 | 0.54 | 77 | 0.59 | 1.002 | 8.89 | 49 | 0.71 | 81 | 0.59 | 0.992 | 15.47 | 53 | 0.52 | 78 | 0.62 |
| Brent futures | MS-ARX | model | 2025-01-02 to 2026-12-01 | 0.999 | 2.06 | 46 | 0.88 | 76 | 0.48 | 489 | 1.004 | 4.63 | 49 | 0.58 | 75 | 0.55 | 1.000 | 8.86 | 48 | 0.97 | 80 | 0.57 | 0.992 | 15.48 | 53 | 0.48 | 76 | 0.63 |
| Brent futures | Historical mean | benchmark | 2025-01-02 to 2026-12-01 | 1.000 | 2.05 | 53 | 0.81 |  | 0.70 | 489 | 1.000 | 4.62 | 50 | 0.71 |  | 0.67 | 1.000 | 8.86 | 48 | 0.75 |  | 0.65 | 1.001 | 15.54 | 50 | 0.53 |  |  |
| Brent futures | AR (direct) | benchmark | 2025-01-02 to 2026-12-01 | 0.999 | 2.04 | 51 | 0.62 |  | 0.52 | 489 | 1.000 | 4.62 | 53 | 0.60 |  | 0.66 | 1.000 | 8.87 | 48 | 1.00 |  | 0.54 | 1.001 | 15.56 | 48 | 0.12 |  | 0.45 |
| WTI futures | No change | benchmark | 2025-01-02 to 2026-12-01 | 1.000 | 2.08 |  |  |  |  | 489 | 1.000 | 4.77 |  |  |  |  | 1.000 | 8.87 |  |  |  |  | 1.000 | 15.87 |  |  |  |  |
| WTI futures | Regime LASSO | model | 2025-01-02 to 2026-12-01 | 1.000 | 2.08 |  | 1.00 | 74 |  | 489 | 1.000 | 4.77 |  | 1.00 | 74 |  | 1.000 | 8.87 |  | 1.00 | 70 |  | 1.000 | 15.87 |  | 1.00 | 64 |  |
| WTI futures | XGBoost | model | 2025-01-02 to 2026-12-01 | 1.000 | 2.08 | 53 | 0.92 | 74 | 0.57 | 489 | 1.003 | 4.77 | 52 | 0.40 | 73 | 0.54 | 1.010 | 8.98 | 45 | 0.26 | 68 | 0.53 | 1.000 | 15.88 | 54 | 0.96 | 61 | 0.56 |
| WTI futures | ARMA-GARCH | model | 2025-01-02 to 2026-12-01 | 1.000 | 2.08 | 52 | 0.90 | 72 | 0.51 | 489 | 1.001 | 4.77 | 50 | 0.54 | 69 | 0.48 | 1.000 | 8.86 | 54 | 0.99 | 73 | 0.51 | 1.000 | 15.87 | 51 | 0.26 | 72 | 0.49 |
| WTI futures | MS-AR | model | 2025-01-02 to 2026-12-01 | 1.000 | 2.08 | 48 | 0.92 | 67 | 0.49 | 489 | 0.999 | 4.77 | 52 | 0.83 | 66 | 0.52 | 1.009 | 9.18 | 44 | 0.33 | 72 | 0.44 | 0.991 | 16.50 | 50 | 0.80 | 70 | 0.60 |
| WTI futures | MS-ARX | model | 2025-01-02 to 2026-12-01 | 1.001 | 2.09 | 48 | 0.46 | 67 | 0.48 | 489 | 1.000 | 4.77 | 51 | 0.97 | 66 | 0.51 | 1.009 | 9.17 | 44 | 0.34 | 72 | 0.44 | 0.992 | 16.51 | 50 | 0.80 | 69 | 0.60 |
| WTI futures | Historical mean | benchmark | 2025-01-02 to 2026-12-01 | 1.000 | 2.08 | 52 | 0.99 |  | 0.69 | 489 | 1.000 | 4.79 | 48 | 1.00 |  | 0.65 | 1.000 | 9.09 | 46 | 1.00 |  | 0.63 | 0.988 | 16.66 | 48 | 0.77 |  | 0.65 |
| WTI futures | AR (direct) | benchmark | 2025-01-02 to 2026-12-01 | 1.000 | 2.08 | 52 | 0.98 |  | 0.68 | 489 | 1.014 | 4.85 | 51 | 0.46 |  | 0.55 | 1.000 | 9.08 | 45 | 0.99 |  | 0.62 | 0.987 | 16.65 | 48 | 0.75 |  | 0.65 |


## Robustness (RMSE / RMSE of no change; below 1 is better)

| Series | Model | Horizon (days) | High-volatility RMSE ratio | Low-volatility RMSE ratio | 2025 RMSE ratio | 2026 RMSE ratio | Worst window RMSE ratio | Best window RMSE ratio | Windows better than no change |
|---|---|---|---|---|---|---|---|---|---|
| Brent futures | Regime LASSO | 1 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0 of 4 |
| Brent futures | Regime LASSO | 5 | 0.998 | 1.000 | 1.000 | 0.998 | 1.000 | 0.997 | 4 of 4 |
| Brent futures | Regime LASSO | 20 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0 of 4 |
| Brent futures | Regime LASSO | 60 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0 of 4 |
| Brent futures | XGBoost | 1 | 1.001 | 0.999 | 1.000 | 1.001 | 1.001 | 0.999 | 1 of 4 |
| Brent futures | XGBoost | 5 | 1.001 | 1.000 | 1.000 | 1.001 | 1.001 | 0.999 | 1 of 4 |
| Brent futures | XGBoost | 20 | 1.001 | 1.000 | 0.999 | 1.001 | 1.002 | 0.999 | 1 of 4 |
| Brent futures | XGBoost | 60 | 1.005 | 0.990 | 0.990 | 1.003 | 1.002 | 0.980 | 3 of 4 |
| Brent futures | ARMA-GARCH | 1 | 0.999 | 1.000 | 1.001 | 0.999 | 1.001 | 0.998 | 1 of 4 |
| Brent futures | ARMA-GARCH | 5 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.999 | 1 of 4 |
| Brent futures | ARMA-GARCH | 20 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.999 | 3 of 4 |
| Brent futures | ARMA-GARCH | 60 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 3 of 4 |
| Brent futures | MS-AR | 1 | 1.001 | 1.000 | 0.997 | 1.002 | 1.006 | 0.995 | 2 of 4 |
| Brent futures | MS-AR | 5 | 1.004 | 1.001 | 1.001 | 1.005 | 1.013 | 0.992 | 2 of 4 |
| Brent futures | MS-AR | 20 | 1.001 | 1.014 | 1.008 | 1.001 | 1.050 | 1.000 | 1 of 4 |
| Brent futures | MS-AR | 60 | 0.989 | 0.998 | 1.000 | 0.989 | 1.033 | 0.984 | 1 of 4 |
| Brent futures | MS-ARX | 1 | 0.998 | 1.004 | 0.996 | 1.000 | 1.005 | 0.991 | 2 of 4 |
| Brent futures | MS-ARX | 5 | 1.004 | 1.001 | 1.002 | 1.004 | 1.014 | 0.989 | 2 of 4 |
| Brent futures | MS-ARX | 20 | 0.998 | 1.013 | 1.009 | 0.999 | 1.047 | 0.997 | 2 of 4 |
| Brent futures | MS-ARX | 60 | 0.988 | 0.998 | 1.001 | 0.988 | 1.043 | 0.984 | 1 of 4 |
| Brent futures | Historical mean | 1 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 2 of 4 |
| Brent futures | Historical mean | 5 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 2 of 4 |
| Brent futures | Historical mean | 20 | 1.000 | 1.000 | 1.000 | 1.000 | 1.001 | 1.000 | 2 of 4 |
| Brent futures | Historical mean | 60 | 1.001 | 1.000 | 1.000 | 1.001 | 1.001 | 0.994 | 2 of 4 |
| Brent futures | AR (direct) | 1 | 0.999 | 1.000 | 1.001 | 0.999 | 1.001 | 0.998 | 1 of 4 |
| Brent futures | AR (direct) | 5 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 2 of 4 |
| Brent futures | AR (direct) | 20 | 1.000 | 1.001 | 1.001 | 1.000 | 1.002 | 1.000 | 1 of 4 |
| Brent futures | AR (direct) | 60 | 1.002 | 1.000 | 1.001 | 1.001 | 1.005 | 0.998 | 1 of 4 |
| WTI futures | Regime LASSO | 1 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0 of 4 |
| WTI futures | Regime LASSO | 5 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0 of 4 |
| WTI futures | Regime LASSO | 20 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0 of 4 |
| WTI futures | Regime LASSO | 60 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0 of 4 |
| WTI futures | XGBoost | 1 | 1.001 | 0.993 | 0.998 | 1.000 | 1.004 | 0.986 | 2 of 4 |
| WTI futures | XGBoost | 5 | 1.007 | 0.988 | 0.992 | 1.007 | 1.012 | 0.991 | 3 of 4 |
| WTI futures | XGBoost | 20 | 1.009 | 1.021 | 0.995 | 1.013 | 1.088 | 0.967 | 1 of 4 |
| WTI futures | XGBoost | 60 | 1.000 | 1.000 | 1.000 | 1.000 | 1.001 | 0.999 | 2 of 4 |
| WTI futures | ARMA-GARCH | 1 | 0.999 | 1.002 | 1.004 | 0.998 | 1.006 | 0.997 | 1 of 4 |
| WTI futures | ARMA-GARCH | 5 | 1.002 | 0.999 | 0.999 | 1.002 | 1.003 | 0.994 | 1 of 4 |
| WTI futures | ARMA-GARCH | 20 | 1.000 | 0.998 | 0.998 | 1.000 | 1.001 | 0.997 | 3 of 4 |
| WTI futures | ARMA-GARCH | 60 | 0.999 | 1.000 | 0.999 | 1.000 | 1.000 | 0.997 | 3 of 4 |
| WTI futures | MS-AR | 1 | 1.000 | 1.001 | 1.001 | 1.000 | 1.006 | 0.998 | 2 of 4 |
| WTI futures | MS-AR | 5 | 0.997 | 1.009 | 1.008 | 0.996 | 1.040 | 0.995 | 3 of 4 |
| WTI futures | MS-AR | 20 | 0.995 | 1.122 | 1.098 | 0.994 | 1.249 | 0.989 | 2 of 4 |
| WTI futures | MS-AR | 60 | 0.989 | 0.994 | 1.019 | 0.978 | 1.250 | 0.956 | 2 of 4 |
| WTI futures | MS-ARX | 1 | 1.001 | 1.001 | 1.000 | 1.001 | 1.007 | 0.996 | 1 of 4 |
| WTI futures | MS-ARX | 5 | 0.998 | 1.009 | 1.009 | 0.997 | 1.042 | 0.996 | 3 of 4 |
| WTI futures | MS-ARX | 20 | 0.995 | 1.122 | 1.097 | 0.994 | 1.250 | 0.989 | 2 of 4 |
| WTI futures | MS-ARX | 60 | 0.990 | 0.994 | 1.019 | 0.978 | 1.253 | 0.956 | 2 of 4 |
| WTI futures | Historical mean | 1 | 1.000 | 1.000 | 1.002 | 0.999 | 1.003 | 0.999 | 2 of 4 |
| WTI futures | Historical mean | 5 | 0.999 | 1.004 | 1.008 | 0.997 | 1.018 | 0.997 | 2 of 4 |
| WTI futures | Historical mean | 20 | 0.992 | 1.068 | 1.054 | 0.991 | 1.152 | 0.983 | 1 of 4 |
| WTI futures | Historical mean | 60 | 0.981 | 0.996 | 1.018 | 0.973 | 1.274 | 0.956 | 2 of 4 |
| WTI futures | AR (direct) | 1 | 1.000 | 1.000 | 1.002 | 1.000 | 1.003 | 1.000 | 2 of 4 |
| WTI futures | AR (direct) | 5 | 1.014 | 1.016 | 0.978 | 1.026 | 1.070 | 0.975 | 2 of 4 |
| WTI futures | AR (direct) | 20 | 0.992 | 1.067 | 1.053 | 0.991 | 1.150 | 0.985 | 2 of 4 |
| WTI futures | AR (direct) | 60 | 0.979 | 0.996 | 1.017 | 0.972 | 1.273 | 0.957 | 2 of 4 |

