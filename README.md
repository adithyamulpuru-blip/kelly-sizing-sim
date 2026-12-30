# Kelly Sizing Under Uncertain Edge

Simulates bankroll growth, drawdown, and ruin risk for a biased coin (win probability `p = 0.55`, 1:1 payout) across Fixed 2%, Half Kelly, Full Kelly, and estimated-edge Kelly sizing.

## Run
```bash
python kelly_sim.py



cat << 'EOF' > kelly_sim.py
import numpy as np
import matplotlib.pyplot as plt


def simulate_known_edge(
    p_true: float = 0.55,
    n_bets: int = 500,
    n_paths: int = 2000,
    seed: int = 42,
):
    rng = np.random.default_rng(seed)
    outcomes = rng.random((n_paths, n_bets)) < p_true

    full_kelly = max(0.0, 2.0 * p_true - 1.0)
    fractions = {
        "Fixed 2%": 0.02,
        "Half Kelly": 0.5 * full_kelly,
        "Full Kelly": full_kelly,
    }

    curves = {}
    for name, f in fractions.items():
        wealth = np.ones((n_paths, n_bets + 1))
        for t in range(n_bets):
            mult = np.where(outcomes[:, t], 1.0 + f, 1.0 - f)
            wealth[:, t + 1] = np.maximum(wealth[:, t] * mult, 1e-12)
        curves[name] = wealth

    return curves, full_kelly


def simulate_uncertain_edge(
    p_true: float = 0.55,
    n_bets: int = 500,
    n_paths: int = 2000,
    prior_wins: int = 5,
    prior_total: int = 10,
    kelly_scale: float = 1.0,
    seed: int = 123,
):
    rng = np.random.default_rng(seed)
    outcomes = rng.random((n_paths, n_bets)) < p_true

    wealth = np.ones((n_paths, n_bets + 1))
    wins = np.full(n_paths, prior_wins, dtype=float)
    total = np.full(n_paths, prior_total, dtype=float)

    for t in range(n_bets):
        p_hat = wins / total
        f = np.clip(kelly_scale * (2.0 * p_hat - 1.0), 0.0, 0.5)
        mult = np.where(outcomes[:, t], 1.0 + f, 1.0 - f)
        wealth[:, t + 1] = np.maximum(wealth[:, t] * mult, 1e-12)

        wins += outcomes[:, t]
        total += 1.0

    return wealth


def max_drawdown(wealth: np.ndarray) -> np.ndarray:
    peaks = np.maximum.accumulate(wealth, axis=1)
    dd = (peaks - wealth) / peaks
    return dd.max(axis=1)


def main():
    curves, full_kelly = simulate_known_edge()
    uncertain_full = simulate_uncertain_edge(kelly_scale=1.0)
    uncertain_half = simulate_uncertain_edge(kelly_scale=0.5)

    print(f"True p = 0.55 | Full Kelly fraction = {full_kelly:.2%}\n")
    print(f"{'Strategy':<22} {'Median Final':>14} {'P(Drawdown > 50%)':>20}")
    print("-" * 58)

    all_series = {**curves, "Est. Full Kelly": uncertain_full, "Est. Half Kelly": uncertain_half}
    for name, w in all_series.items():
        med_final = np.median(w[:, -1])
        prob_dd_50 = np.mean(max_drawdown(w) > 0.50)
        print(f"{name:<22} {med_final:>14.2f}x {prob_dd_50:>19.1%}")

    fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 4.8))

    for name, w in curves.items():
        ax1.plot(np.median(w, axis=0), label=f"{name} (Known p)")
    ax1.plot(np.median(uncertain_full, axis=0), "--", label="Est. Full Kelly")
    ax1.plot(np.median(uncertain_half, axis=0), "--", label="Est. Half Kelly")
    ax1.set_yscale("log")
    ax1.set_title("Median Bankroll Path (Log Scale)")
    ax1.set_xlabel("Bet #")
    ax1.set_ylabel("Bankroll Multiple")
    ax1.legend(fontsize=8)
    ax1.grid(True, alpha=0.3)

    labels = list(all_series.keys())
    dd_vals = [np.mean(max_drawdown(w) > 0.50) * 100 for w in all_series.values()]
    ax2.bar(labels, dd_vals)
    ax2.set_title("Probability of >50% Drawdown")
    ax2.set_ylabel("Percentage (%)")
    ax2.tick_params(axis="x", rotation=25)
    ax2.grid(True, axis="y", alpha=0.3)

    plt.tight_layout()
    plt.savefig("kelly_results.png", dpi=150)
    print("\nSaved chart to kelly_results.png")


if __name__ == "__main__":
    main()
