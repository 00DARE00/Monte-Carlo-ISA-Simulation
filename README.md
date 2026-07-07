# Monte Carlo Simulation: Long-Term ISA Growth Projection

An Excel-based Monte Carlo simulation modelling the long-term growth of a
Stocks & Shares ISA under two different stochastic return assumptions,
each run across 10,000 simulated 40-year paths.

## Project Overview

Deterministic projections (a single fixed growth rate compounded over time)
hide the range of outcomes an investor could realistically experience.
This project instead simulates the portfolio's growth thousands of times,
each time drawing a different random sequence of annual returns, to build
a full distribution of possible outcomes rather than a single point
estimate.

Two return-generating models are built and compared:

| Model | Return distribution | Sheet |
|---|---|---|
| **Arithmetic Normal Model** | Returns drawn from a Normal distribution | `Arithmetic Normal Model` |
| **Geometric Brownian Motion (GBM)** | Returns drawn from a lognormal distribution | `Geometric Brownian Motion` |

Both models use the same inputs — a £6,000 annual contribution, 7% expected
return, 15% volatility, over a 40-year horizon — and each runs **10,000
simulations** via an Excel Data Table, so the two can be compared on equal
terms. See [`docs/model_assumptions.md`](docs/model_assumptions.md) for the
full methodology and the reasoning behind using two models.

## Key Results

| Metric | Arithmetic Normal | GBM |
|---|---|---|
| Mean (Year 40) | £1,276,837 | £1,282,385 |
| Median (Year 40) | £1,003,622 | £1,004,926 |
| Standard Deviation | £974,585 | £991,590 |
| 5th percentile | £348,950 | £340,618 |
| 95th percentile | £3,107,330 | £3,177,879 |

Full breakdown in [`data/simulation_summary_statistics.csv`](data/simulation_summary_statistics.csv).

The mean sits well above the median in both models — a right-skewed
distribution typical of compounding returns, where a small number of
strong-return paths pull the average up while the more "typical" outcome
is lower.

### Distribution of Simulated Outcomes

**Arithmetic Normal Model**

![Arithmetic Normal Model Histogram](screenshots/arithmetic_normal_histogram.png)

**Geometric Brownian Motion**

![GBM Histogram](screenshots/gbm_histogram.png)

## How It Works

1. **Random return generation** — each year's return is drawn using
   `NORM.INV(RAND(), μ, σ)` (Arithmetic model) or an exponentiated,
   drift-adjusted Normal draw (GBM), so every recalculation produces a
   fresh 40-year path.
2. **Year-by-year compounding** — the annual contribution is added and the
   balance compounds at that year's simulated return, for 40 years.
3. **10,000-iteration Data Table** — an Excel Data Table repeats the
   40-year projection 10,000 times and captures the final balance from
   each run into a results column.
4. **Statistical summary** — mean, median, standard deviation, and key
   percentiles (5th / 25th / 75th / 95th) are calculated across all 10,000
   outcomes.
5. **Histogram** — the full set of 10,000 outcomes is visualised as a
   distribution to show the realistic spread of results, not just a
   single average.

## Repository Structure

```
├── Monte_Carlo_Simulation.xlsx          # Full working model (both sheets)
├── data/
│   └── simulation_summary_statistics.csv
├── docs/
│   └── model_assumptions.md             # Methodology, formulas, and rationale
└── screenshots/
    ├── arithmetic_normal_histogram.png
    └── gbm_histogram.png
```

## Tools Used

- **Microsoft Excel** — `NORM.INV`, `RAND`, Data Tables, `PERCENTILE.INC`,
  `COUNTIFS`, native histogram charting

## Notes on Interpretation

This is an educational/illustrative model, not financial advice. Real
returns are not independent and identically distributed year to year
(they exhibit volatility clustering and autocorrelation), so both models
here are simplifications. The comparison is intended to demonstrate
simulation technique and the practical difference between arithmetic and
lognormal return assumptions, not to predict actual future ISA performance.

## Author

**Oluwadamilare Adedigba Ojeleke (Dare)**
Business Computing student, University of Stirling
[GitHub](https://github.com/00DARE00) · [LinkedIn](https://www.linkedin.com/in/oluwadamilare-ojeleke)
