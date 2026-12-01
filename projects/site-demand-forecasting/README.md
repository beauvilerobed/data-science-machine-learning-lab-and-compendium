# Site Demand Forecasting

Projects daily volume for a proposed car wash from road traffic, local market and tunnel length, compares three models, and turns the best one into a go/no-go recommendation across three candidate sites.

**Notebook:** [`site_demand_forecasting.ipynb`](site_demand_forecasting.ipynb)

The 100 sites are simulated. The approach mirrors a production location-feasibility workflow.

## Results (held-out, 20 repeats of 5-fold cross-validation)

| Model | Typical miss | Ranks the stronger site (2x business) |
|---|---|---|
| Same guess (baseline) | 36% | 29% |
| Traffic only (baseline) | 38% | 71% |
| Linear regression | 22% | 92% |
| Gradient boosting | 26% | 91% |
| **Car count model** | **22%** | **93%** |

- The domain formula and linear regression tie; gradient boosting trails. All three clearly beat traffic alone.
- A simulated 25th-75th range holds 49% of actual volumes (target 50%).
- Decision: the candidate on the busiest road is a coin flip on breakeven; a mid-size-town site is the pick.

Requires numpy, pandas, scikit-learn and matplotlib.
