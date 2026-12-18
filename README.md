# Halal Quant: An Interest-Free, Shariah-Screened Portfolio System

**Bayesian Shrinkage, Regime Filtering and Accelerated Gradient Optimisation**

**Authors:** Mohammed Naief Abdul Kareem, Mohammed Rayyan Abdul Moiz, Maheen, Zuha Maryam

## Abstract

Investors who follow Islamic law cannot borrow at interest, sell short, or earn interest on cash. This paper builds a long-only, unlevered portfolio system combining Shariah screening, Bayesian shrinkage of factor premia, a hidden-Markov regime filter, Ledoit-Wolf risk estimation, and an accelerated projected-gradient optimiser. The system is evaluated through Monte Carlo simulation across 50 simulated markets.

## Problem

Most quantitative portfolio methods assume leverage, short selling, and interest-bearing cash. These assumptions do not work for Shariah-compliant investors.

## Research Gap

Existing research usually studies Shariah screening, factor investing, regime detection, or portfolio optimisation separately. There is limited work testing whether these methods still work together under interest-free, long-only, and unlevered constraints, especially using simulated markets where the true factor premia are known.

## Objectives

- Build a complete Shariah-screened portfolio system
- Test whether Bayesian shrinkage recovers real factor premia
- Check whether the system creates false alpha when no alpha exists
- Compare performance against a halal equal-weight benchmark
- Measure tail risk using Monte Carlo simulation

## Methodology

![System Architecture](https://raw.githubusercontent.com/zuhamaryam/zuhamaryam/main/assets/architecture.png)

## Results

### Out-of-Sample Wealth and Drawdown

![Wealth and Drawdown](https://raw.githubusercontent.com/zuhamaryam/zuhamaryam/main/assets/wealth_drawdown.png)

### Performance Across 50 Simulated Worlds

![Results Across 50 Worlds](https://raw.githubusercontent.com/zuhamaryam/zuhamaryam/main/assets/results_50_worlds.png)

### Five-Year Monte Carlo Risk

![Monte Carlo Risk](https://raw.githubusercontent.com/zuhamaryam/zuhamaryam/main/assets/monte_carlo.png)
| Strategy | Sharpe | CAGR | Max Drawdown | Turnover | Win Rate vs Halal-EW |
|---|---:|---:|---:|---:|---:|
| **HQ-Full** | **0.81** | **13.9%** | **-32.8%** | 1.9x | **70%** |
| No-Bayes | 0.81 | 13.8% | -32.8% | 2.0x | 64% |
| No-Regime | 0.79 | 13.7% | -32.3% | 1.4x | 66% |
| Halal Equal Weight | 0.72 | 11.9% | -35.6% | 0.7x | - |
| Conventional Equal Weight | 0.66 | 9.9% | -33.4% | 0.5x | 30% |

### Interpretation

- HQ-Full achieved a Sharpe ratio of **0.81**, compared with **0.72** for the halal equal-weight benchmark.
- This is an improvement of approximately **+0.09 Sharpe**.
- Maximum drawdown improved from **-35.6%** to **-32.8%**, a reduction of about **2.8 percentage points**.
- HQ-Full outperformed the benchmark in **70% of the 50 simulated worlds**.
- The paired Sharpe improvement was statistically significant (**p = 0.001**).
- No individual component was independently significant, suggesting that the benefit came from the combined system rather than one single technique.
- In the null-alpha world, the system did not produce spurious alpha.

### Five-Year Monte Carlo Risk

![Monte Carlo Risk](assets/monte_carlo.png)

| Generator | Probability of Loss | Median Wealth | CVaR95 | Probability of Drawdown >30% |
|---|---:|---:|---:|---:|
| Gaussian | 19.7% | 1.41x | 38.0% | 45.6% |
| Bootstrap | 21.6% | 1.39x | 42.9% | 56.2% |
| HMM | 18.2% | 1.44x | 39.0% | 47.0% |

> **Note:** All results are based on Monte Carlo simulation and do not establish live-market profitability.

## Limitations

- All performance results are simulated.
- No licensed point-in-time real market data was used.
- Results do not prove live-market profitability.
- Shariah screening rules require review by qualified scholars.

## Future Work

- Validation using real market data
- Sukuk and currency modelling
- Multi-factor Bayesian models
- Independent Shariah-board review

## Keywords

Islamic Finance, Halal Investing, Bayesian Shrinkage, Hidden Markov Model, Monte Carlo Simulation, Portfolio Optimisation
