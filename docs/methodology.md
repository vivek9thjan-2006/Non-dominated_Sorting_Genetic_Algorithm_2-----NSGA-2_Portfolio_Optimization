# Methodology

## Portfolio objectives
- Objective 1: maximize annualized expected portfolio return.
- Objective 2: minimize annualized standard deviation (volatility).

The optimizer works with the minimization vector `[-return, risk]`.

## NSGA-II outline
1. Generate candidate portfolios and repair them to feasibility.
2. Evaluate both objectives.
3. Rank solutions by fast non-dominated sorting.
4. Calculate crowding distance within fronts.
5. Select parents with rank/crowding binary tournament.
6. Apply simulated binary crossover and polynomial mutation, with exchange mutation.
7. Repair and evaluate offspring.
8. Merge parent and offspring populations; environmental selection retains the best population.
9. Repeat and return the nondominated set.

## Constraints
The notebook supports full investment, long-only weights, a maximum number of held assets and per-asset minimum/maximum weights.

## Validation
The notebook includes component checks, an out-of-sample split, classical Markowitz comparison, multiple random seeds, and sensitivity analysis.

## Data warning
The included CSVs are synthetic. For meaningful financial analysis, obtain verified market data, document the period and source, and consider survivorship bias, transaction costs, taxes, liquidity and regime shifts.
