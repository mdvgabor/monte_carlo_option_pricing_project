# Monte Carlo derivatives pricing and risk report

This project prices a European option with Monte Carlo simulation and compares the result with the Black-Scholes analytical benchmark.

## Main result

The model prices a one-year European call option with spot `100`, strike `100`, risk-free rate `4.50%`, dividend yield `1.00%`, and volatility `22.00%`.

| Metric | Value |
| --- | ---: |
| Black-Scholes benchmark | `10.332574` |
| Best Monte Carlo estimator | `Control variate` |
| Best Monte Carlo price | `10.319076` |
| Standard error | `0.012550` |
| Absolute error vs Black-Scholes | `0.013498` |
| Put-call parity residual | `0.000000` |
| Delta | `0.600578` |
| Vega per 1 volatility point | `0.380068` |
| Rho per 1bp | `0.004975` |

The control variate estimator gives the lowest standard error among the tested Monte Carlo methods. The final Monte Carlo price is close to the analytical Black-Scholes benchmark, and the put-call parity check is satisfied to rounding precision.

<img src="./assets/pricing_comparison.png" alt="Pricing comparison" width="100%">

## Contents

- Monte Carlo pricing under geometric Brownian motion
- Black-Scholes benchmark
- Put-call parity check
- Antithetic variates and control variate variance reduction
- Convergence analysis
- Delta, vega and rho estimation with finite differences
- Spot and volatility scenario analysis
- Summary tables and plots

## Run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook mc_sim.ipynb
```

The HTML file contains a formatted report version of the notebook results.

## Key plots

The terminal price distribution shows the simulated risk-neutral stock prices at maturity.

<img src="./assets/terminal_distribution.png" alt="Terminal distribution" width="100%">

The convergence plot shows how the Monte Carlo estimate stabilizes as the number of simulated paths increases.

<img src="./assets/convergence.png" alt="Convergence" width="100%">

The scenario heatmap shows how the option price changes under spot and volatility shocks.

<img src="./assets/scenario_heatmap.png" alt="Scenario heatmap" width="100%">

## Limitations

- The underlying follows geometric Brownian motion with constant volatility.
- The model prices European exercise only.
- Volatility, rate and dividend yield are input assumptions, not calibrated from market data.
- Rates and dividends are flat over the option lifetime.
- Monte Carlo prices have sampling error, reported through confidence intervals.
- Greeks are estimated with finite differences and can depend on bump size.
- The setup is single-asset and does not include correlation or multi-factor risk.
- Transaction costs, liquidity and market impact are outside the model.
