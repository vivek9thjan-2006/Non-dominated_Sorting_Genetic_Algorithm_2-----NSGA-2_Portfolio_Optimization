# 📈 Portfolio Optimization with NSGA-II

**Multi-objective stock portfolio optimization** balancing annualized expected return against annualized volatility using a custom NSGA-II implementation.

> ⚠️ Educational project only. The bundled prices are synthetic demonstration data, not market data or investment advice.

## Highlights
- NSGA-II implemented from scratch: non-dominated sorting, crowding distance, tournament selection, SBX crossover, polynomial mutation, exchange mutation and constraint repair.
- Two objectives: maximize expected return and minimize volatility.
- Constraints: cardinality, weight bounds and full-investment normalization.
- Exploratory plots, Pareto front, convergence, back-testing, Markowitz comparison, multi-seed robustness, sensitivity analysis and Monte Carlo.
- Reproducible random seed and CSV exports.

## Repository
```text
NSGA2_Portfolio_GitHub/
├── NSGA2_Portfolio_Optimization.ipynb
├── data/                 # simulated sample data
├── figures/               # extracted notebook graph outputs
├── docs/                  # methodology overview
├── results/               # output location
├── requirements.txt
├── LICENSE
└── .gitignore
```

## Run
1. Install Python 3.10+.
2. `python -m venv .venv` and activate it.
3. `pip install -r requirements.txt`
4. Launch `jupyter notebook` or `jupyter lab`.
5. Open `NSGA2_Portfolio_Optimization.ipynb` and run all cells.

The notebook searches the working directory and `data/` for `stock_prices.csv` and `stock_info.csv`. Optional live-data download uses `yfinance` and the `USE_REAL_DATA` setting. Internet access and data provider availability are required.

## Objective formulation
For weights \(w\), expected annual return is \(R(w)=w^T\mu\), annualized volatility is \(\sigma(w)=\sqrt{w^T\Sigma w}\). NSGA-II minimizes \((-R(w),\sigma(w))\) while enforcing feasibility.

## Responsible interpretation
Estimates are noisy, back-tests can overfit, synthetic data is illustrative, and results omit transaction costs, taxes, slippage, liquidity and changing regimes. Never treat generated allocations as personalized financial advice.

## References
- Deb et al. (2002), *A fast and elitist multiobjective genetic algorithm: NSGA-II*, IEEE Transactions on Evolutionary Computation.
- Markowitz (1952), *Portfolio Selection*, Journal of Finance.
- Ledoit & Wolf (2004), covariance shrinkage estimation.
