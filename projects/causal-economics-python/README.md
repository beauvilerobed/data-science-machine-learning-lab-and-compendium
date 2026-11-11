# Measuring What Works: Causal Economics in Python

Using experiments and causal machine learning to measure the effects of real economic programs and policies, built up from Python, pandas, and scientific computing fundamentals.

## Highlights

- **Who benefits from a cash transfer?** ([economics-applications/heterogeneity-effects.ipynb](economics-applications/heterogeneity-effects.ipynb))
  Heterogeneous treatment effects of Indonesia's PKH conditional cash transfer, a randomized experiment assigned at the district level, estimated with generic ML inference (best linear projection of the CATE, GATES) and causal forests.
- **How big is the gender wage gap net of confounders?** ([economics-applications/machine-learning-in-economics.ipynb](economics-applications/machine-learning-in-economics.ipynb))
  The conditional gender wage gap in the 2018 CPS, estimated with Double ML on a partially linear regression so flexible ML controls for worker and job characteristics.

## Contents

- `economics-applications/`: heterogeneous effects, ML in economics (Double ML), a recidivism risk-score case study (calibration and fairness tradeoffs), social and economic networks, working with text
- `data-science-tools/`: regression, classification, mapping, plotting
- `working-with-data/`: pandas indexing, cleaning, merging, reshaping, groupby, time series
- `scientific-computing/`: NumPy, linear algebra, randomness, optimization, plotting
- `python-fundamentals/`: basics, collections, control flow, functions
