# Wind generation and day-ahead electricity prices (Germany-Luxembourg, 2024)

Course project for **CS-E5710 Bayesian Data Analysis** (Aalto University, 2026).

How is daily German wind generation associated with the Germany-Luxembourg day-ahead price in 2024, after accounting for solar generation, grid load, weekends and the annual cycle?

## Models

Three Bayesian regressions fitted with PyMC (NUTS, 4 chains × 1,000 draws):

- **G**: Gaussian regression (reference)
- **T**: Student t regression (robust to large price deviations)
- **H**: Student t regression with hierarchical weekly effects

## Main result

Under model H, 10 GW more daily mean wind is associated with a price difference of **−24.5 EUR/MWh** (95% credible interval −26.5 to −22.6), holding solar, load and calendar terms fixed. The estimate is stable under narrower priors. Nominal 90% predictive intervals cover only about 62–63% of later prices, so the models are not reliable price forecasts, especially on high-residual-load days.

## Files

| File | What it is |
| --- | --- |
| `Report.pdf` | Final report |
| `Analysis.ipynb` | Full analysis notebook (data checks, models, diagnostics, predictive checks, LOO, later-date evaluation) |
| `data/prices.json` | Frozen API response: hourly day-ahead prices, DE-LU, 2024 |
| `data/power.json` | Frozen API response: quarter-hourly German public power (wind, solar, load), 2024 |

## Data

Daily series built from the Fraunhofer ISE [Energy-Charts API](https://api.energy-charts.info/) (prices: Bundesnetzagentur/SMARD, CC BY 4.0). The frozen API responses retrieved on 29 November 2026 are in `data/`; the notebook checks their SHA-256 checksums before use, so it can be rerun from this repository.
