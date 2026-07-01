# AlphaHedgeQuant — Deep Carousel Pack (Dark Premium)
**12 posts · 84 slides · 1080×1080 · dark theme · academic tone**

Each post follows one structure: **concept + origin → the foundational breakthrough → assumptions/components → derivation/mechanism → formula → chart → limitations**. No taglines, no hooks, no emojis. References included where relevant.

---

## POSTING SCHEDULE (6 weeks · 2/week)

Suggested windows (IST): Tue & Thu, 8:00–9:30 AM or 8:30–10:00 PM. The order moves from foundational to applied so a new follower can read the feed as a curriculum.

| Week | Day | Post | Topic |
|------|-----|------|-------|
| 1 | Tue | 11 | Itô's Lemma (the mathematical bedrock) |
| 1 | Thu | 05 | Black–Scholes–Merton |
| 2 | Tue | 06 | The Option Greeks |
| 2 | Thu | 01 | Cointegration |
| 3 | Tue | 03 | Ornstein–Uhlenbeck / mean reversion |
| 3 | Thu | 02 | Kalman Filter |
| 4 | Tue | 04 | Hidden Markov Models |
| 4 | Thu | 10 | Principal Component Analysis |
| 5 | Tue | 09 | Modern Portfolio Theory |
| 5 | Thu | 08 | GARCH |
| 6 | Tue | 07 | VaR vs Expected Shortfall |
| 6 | Thu | 12 | Volatility Risk Premium |

---

## CAPTIONS

### 01 — Cointegration
Two asset prices can each wander without a fixed mean, yet still be bound together by a stable long-run relationship. That is cointegration, formalised by Engle and Granger in 1987 (Engle shared the 2003 Nobel).

The distinction from correlation is fundamental. Correlation is a property of returns and is fragile under stress. Cointegration is a property of price levels: a specific linear combination of two non-stationary series is itself stationary, with a fixed mean it is pulled back toward. That combination — the spread — is what you trade.

This carousel covers the unit-root problem, the two-step Engle–Granger test, the z-score signal, and the conditions under which a cointegrating relationship can break.

Reference: Engle, R. & Granger, C. (1987), Econometrica.
#quantfinance #cointegration #statarb #pairstrading #econometrics #timeseries #quanttrading #mathematicalfinance

---

### 02 — Kalman Filter
Introduced by Rudolf Kálmán in 1960 and first used in the Apollo guidance computer, the Kalman filter is the optimal linear estimator of a hidden state from noisy measurements under Gaussian assumptions.

In trading, the "hidden state" is often a quantity you cannot observe directly — a true hedge ratio that drifts over time. The filter maintains a belief plus its uncertainty, predicts forward with a model, then corrects with each new observation, weighting the two by the Kalman gain.

The carousel walks through the predict–update loop, the gain's role, and the linear-Gaussian assumptions that nonlinear extensions later relaxed.

Reference: Kálmán, R. E. (1960), Journal of Basic Engineering.
#quantfinance #kalmanfilter #statespace #estimation #algotrading #quanttrading #hedging #signalprocessing

---

### 03 — Ornstein–Uhlenbeck Process
The Ornstein–Uhlenbeck process, introduced in 1930 to describe the velocity of a Brownian particle, is the canonical continuous-time model of mean reversion.

It adds a restoring force to Brownian motion: the further a value strays from its mean, the harder it is pulled back. Three parameters describe it — the speed of reversion, the long-run mean, and the volatility of shocks — and from the speed comes the half-life, the expected time to close half the gap.

Covered here: the intuition, the stochastic differential equation, why discretising it yields an AR(1), and why a drifting mean is the main practical risk.

Reference: Uhlenbeck, G. & Ornstein, L. (1930), Physical Review.
#quantfinance #meanreversion #ornsteinuhlenbeck #stochasticprocesses #statarb #quanttrading #timeseries

---

### 04 — Hidden Markov Models
Markets often behave as if switching between unobservable regimes — calm, crisis, range-bound. A Hidden Markov Model treats the regime as a latent Markov state that emits observable returns, and infers the most likely state sequence from data alone.

Developed through the Baum–Welch work of the 1960s and foundational in speech recognition, HMMs let a strategy become regime-aware: filtering signals, scaling risk, and rotating models as the inferred state changes.

The carousel covers transition and emission distributions, the EM-based estimation, and the real risk of overfitting states to noise.

#quantfinance #hiddenmarkovmodel #regimedetection #machinelearning #riskmanagement #quanttrading #markets

---

### 05 — Black–Scholes–Merton
Published in 1973, the Black–Scholes–Merton model gave finance its first closed-form fair value for European options. The insight was the method, not the formula: holding an option against a precisely sized stock position builds a riskless portfolio, which by no-arbitrage must earn the risk-free rate. The stock's expected return cancels, leaving a price that depends only on observable inputs and volatility.

This carousel covers the problem it solved, its assumptions, the pricing PDE that Itô's lemma and delta-hedging produce, the closed-form solution, and where its assumptions fail. Note that N(d₂) is the risk-neutral probability of finishing in the money — not the real-world probability.

Reference: Black & Scholes (1973), JPE; Merton (1973), Bell Journal.
#quantfinance #blackscholes #optionspricing #derivatives #volatility #mathematicalfinance #financialengineering

---

### 06 — The Option Greeks
The Greeks are the partial derivatives of an option's price with respect to each input. They isolate distinct risks: delta (spot), theta (time), vega (volatility), and the second-order gamma (the rate of change of delta).

Because each Greek holds everything else fixed, a desk can hedge one risk while leaving another deliberately exposed — delta-hedging to isolate volatility, gamma-scalping to monetise realised movement, selling premium to collect theta.

The carousel separates first- and second-order Greeks, shows the delta/gamma curve, and notes that the Greeks inherit every assumption of Black–Scholes.

#quantfinance #optionsgreeks #delta #gamma #theta #vega #derivatives #optionstrading

---

### 07 — Value at Risk vs Expected Shortfall
Value at Risk reports a quantile of the loss distribution — the loss a portfolio will not exceed with some confidence. It is intuitive and widely mandated, but it says nothing about losses beyond that threshold and is not sub-additive, meaning it can penalise diversification.

Expected Shortfall averages all losses worse than VaR. It is coherent, which is why Basel moved capital requirements toward it. The carousel contrasts the two, shows them on a loss distribution, and notes that both ultimately depend on a model of the tail that historical data under-samples.

Reference: Artzner et al. (1999), Mathematical Finance.
#quantfinance #riskmanagement #valueatrisk #expectedshortfall #basel #financialrisk #portfoliomanagement

---

### 08 — The GARCH Family
Real returns violate constant volatility: large moves cluster, tails are fat, and volatility mean-reverts. Engle's 1982 ARCH model (1982 Nobel) made variance depend on recent shocks; Bollerslev's 1986 GARCH added a term for past variance, giving volatility a smoothly decaying memory with very few parameters.

The carousel covers the stylised facts, the GARCH(1,1) recursion, why the persistence term matters, and the asymmetry that extensions like EGARCH and GJR were built to capture.

Reference: Engle (1982), Econometrica; Bollerslev (1986), J. Econometrics.
#quantfinance #garch #volatility #econometrics #timeseries #riskmanagement #optionstrading

---

### 09 — Modern Portfolio Theory
Harry Markowitz's 1952 work (1990 Nobel) reframed investing around the trade-off between risk and return at the portfolio level. Its central insight is that risk is not additive: assets that do not move in lockstep combine into something less volatile than either alone.

For every target return there is a minimum-variance portfolio; together they trace the efficient frontier. The carousel covers the variance formula, the role of the covariance matrix, and the estimation error that makes naive optimisation fragile — and why shrinkage methods like Ledoit–Wolf are used in practice.

Reference: Markowitz, H. (1952), Journal of Finance.
#quantfinance #portfoliotheory #markowitz #diversification #assetallocation #riskmanagement #investing

---

### 10 — Principal Component Analysis
Hundreds of correlated assets are driven by a handful of shared forces. PCA, dating to Pearson (1901) and Hotelling (1933), rotates return data onto orthogonal axes ordered by the variance each explains. In equities, the first component behaves like the market and the next few like sectors.

Strip those common factors out and the residual is idiosyncratic — the basis of statistical arbitrage. The carousel covers the eigen-decomposition, the eigenvalue ranking, the eigen-portfolio trade, and the caution that maximum variance is not the same as predictability.

#quantfinance #pca #statarb #factorinvesting #dimensionalityreduction #machinelearning #quanttrading

---

### 11 — Itô's Lemma
Asset prices modelled by Brownian motion are continuous but nowhere differentiable, so the ordinary chain rule does not apply. Kiyosi Itô's 1951 lemma rebuilds calculus for such processes, adding a second-order term that arises because, for Brownian motion, (dW)² behaves like dt rather than vanishing.

That extra ½σ² term is the entire difference between ordinary and stochastic calculus — and setting the drift to zero in it derives Black–Scholes. The carousel covers why ordinary calculus fails, the lemma itself, its convexity intuition, and the continuous-path assumption that jump models extend.

Reference: Itô, K. (1951).
#quantfinance #stochasticcalculus #itoslemma #brownianmotion #mathematicalfinance #derivativespricing #quant

---

### 12 — The Volatility Risk Premium
Across markets, the implied volatility priced into options tends to exceed the volatility the underlying actually realises. The gap is a compensation premium: option buyers pay for protection, and sellers are paid for bearing crash risk — financial markets' version of an insurance premium.

Harvesting it means systematically selling volatility, a positive-carry but negatively skewed profile: frequent small gains, rare large losses. The carousel covers the IV–RV gap, the trade structure, and why disciplined tail hedging is non-negotiable — the premium exists precisely because the tail is real.

#quantfinance #volatility #volatilityriskpremium #optionstrading #optionselling #riskmanagement #tailrisk

---

## NOTES
- **Charts are schematic** — simulated data illustrating the shape of each concept, not live AHQ output or real series. Caption them as illustrative if asked.
- **Math is simplified for the format** — full derivations live on the AHQ learning hub, which the closing slides point to. This is deliberate: the posts teach the idea; the platform teaches the rigour.
- **Tone is educational, not promotional.** The only call-to-action is the closing slide linking each topic to where it's implemented or taught on AHQ.
