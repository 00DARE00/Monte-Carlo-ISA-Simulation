# Model Assumptions & Business Context

## Objective

Estimate the range of possible outcomes for a long-term Stocks & Shares ISA
portfolio using Monte Carlo simulation, rather than relying on a single
deterministic growth projection. Two return-generating processes are modelled
side by side so their outputs can be compared directly.

## Inputs

| Parameter | Value |
|---|---|
| Annual contribution | £6,000 |
| Expected annual return (μ) | 7% |
| Annual volatility (σ) | 15% |
| Time horizon | 40 years |
| Iterations per model | 10,000 |

These are illustrative long-run assumptions for a diversified equity
portfolio, not a forecast for any specific fund or product.

## Model 1: Arithmetic Normal Model

Each year's return is drawn independently from a Normal distribution:

```
Return_t ~ Normal(μ, σ)
```

Implemented in Excel as:
```
=NORM.INV(RAND(), μ, σ)
```

This is the simpler of the two approaches. Because returns are normally
(not lognormally) distributed, the model has a small probability of
generating a return below -100% in any given year, which is not
financially realistic — a limitation worth noting when presenting results.

## Model 2: Geometric Brownian Motion (GBM)

Returns are lognormally distributed, which better reflects how compounding
asset prices actually behave and rules out returns below -100%:

```
Return_t = exp( (μ - 0.5·σ²) + σ·Z ) - 1,   where Z ~ Normal(0,1)
```

The `-0.5·σ²` drift adjustment corrects for the fact that the arithmetic
mean and geometric (compounded) mean diverge under lognormal compounding —
without it, the simulation would systematically overstate long-run growth.

## Simulation mechanics

- Each model runs a 40-year year-by-year projection where the annual
  contribution is added at the start of the year and the full balance
  compounds at the randomly drawn return for that year.
- An Excel **Data Table** (`{=TABLE(,)}`) is used to re-run the 40-year
  projection 10,000 times, capturing the final year-40 balance for each
  iteration into a dedicated results column.
- Recalculating the workbook (F9) draws a fresh set of random numbers and
  produces a new set of 10,000 outcomes.

## Outputs produced

- **Summary statistics**: mean, median, standard deviation of the final
  balance across all 10,000 iterations
- **Percentiles**: 5th, 25th, 75th, and 95th percentile outcomes, giving a
  practical sense of downside and upside scenarios
- **Histogram**: distribution of the 10,000 simulated Year-40 balances

## Why compare two models

Presenting both models side by side demonstrates:
1. Understanding of the difference between arithmetic and lognormal return
   assumptions, and why that distinction matters for compounding over long
   horizons.
2. That the choice of model has a measurable — if in this case modest —
   effect on the shape and spread of the projected outcome distribution.
