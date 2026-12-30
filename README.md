# Kelly Sizing Under Uncertain Edge

Simulates bankroll growth, drawdown, and ruin risk for a biased coin (p = 0.55, 1:1 payout) across known-edge and estimated-edge Kelly sizing.

## Results (2,000 paths, 500 bets)

| Strategy | Median Final | P(Drawdown > 50%) |
| --- | ---: | ---: |
| Fixed 2% | 2.46x | 0.7% |
| Half Kelly | 6.53x | 58.2% |
| Full Kelly | 12.23x | 100.0% |
| Est. Full Kelly | 2.53x | 96.5% |
| Est. Half Kelly | 3.41x | 70.8% |

## Takeaway
Estimating edge online (Est. Full Kelly) collapses median wealth from 12.23x to 2.53x while keeping drawdown risk at 96.5%. Fractional sizing (Est. Half Kelly) improves median wealth to 3.41x and cuts >50% drawdown odds to 70.8%.

## Chart
![Kelly Results](kelly_results.png)

## Run
Run `python kelly_sim.py` inside the `.venv` environment.
