# Convex Lake Research

Research notebooks built on Convex Lake's own historical market data.

## Notebooks

- **`brier_score_by_category.ipynb`** — Prediction market calibration by category, computed
  directly from Polymarket candles data across 12 categories, checked at five points through
  each market's observed lifetime (10%/25%/50%/75%/90%). Finds that calibration is not just
  domain-specific in level (entertainment/tech/people well-calibrated, sports/esports
  poorly-calibrated) but in dynamics — some categories sharpen sharply as resolution
  approaches, others (notably sports) barely improve at all.

- **`kalshi_btc_liquidity.ipynb`** — Full census (all 932,485 locally downloaded files, no
  sampling) of Kalshi's BTC hourly strike-ladder markets. Finds 12.2% of listed markets ever
  trade, a -0.318 correlation between volume and spread, and a moneyness-vs-spread proxy that
  initially ran backwards because of dead default quotes — corrected at the row level, which
  then exposes a second, unexplained quoting artifact confirmed across 665,000+ rows.

- **`polymarket_weather_calibration_by_city.ipynb`** — Full census of Polymarket's weather
  markets, by city. Finds Atlanta calibrates best and Seoul worst, with London and New York
  (the two highest-volume cities by far) sitting in the middle of the pack — sample size
  doesn't predict calibration (r = 0.28, not significant). A multi-checkpoint breakdown shows
  every city sharpens toward resolution and converges to a tight band by 90% of a market's
  lifetime, regardless of its mid-life ranking.

- **`copytrading_slippage_simulation.ipynb`** — Can you copytrade a profitable
  prediction-market account? Real accounts, real trades, real millisecond-resolution order
  books on Predict.fun and Limitless, with a round-trip latency model grounded in each
  venue's actual settlement architecture (off-chain matching vs. on-chain Base
  confirmation). Reconstructs real equity curves: a directional strategy survives
  copytrading with a ~5% haircut; a thin-margin arbitrage strategy goes from a real
  +$45,492 profit to a loss on the identical trades, because its edge is smaller than the
  tail risk a realistic delay exposes it to.

- **`kalshi_implied_distribution.ipynb`** — Reconstructing Kalshi's implied BTC probability
  distribution from a single hour's 186-strike ladder. Finds 91.4% of strikes sit at the
  exchange's minimum-tick default, not a real quote; filtering to the 13 genuinely live
  strikes turns an uninterpretable spiky scatter into a clean, single-peaked density curve
  — evidence that Kalshi's narrow strike buckets behave like a probability density, not a
  cumulative distribution, and that a peak-finding read is more robust than a 0.5-crossing
  median for this contract structure.

- **`avellaneda-stoikov-perpetuals-example.ipynb`** — A worked implementation of the
  Avellaneda & Stoikov (2008) optimal market-making model on BTCUSDT perpetuals across four
  venues (Binance, OKX, Hyperliquid, Deribit) using ConvexLake L2 order-book data for
  2026-11-04. Runs a full NautilusTrader backtest over a 4-hour window, then sweeps the two
  key model parameters (risk-aversion γ and market-impact rate κ) across a 4×4 grid. Finds
  that κ is the dominant lever — tighter spreads (κ = 0.5) reduce losses by ~19% vs the
  default — and that the trending session explains all venues losing: the model's
  mean-reversion assumption breaks down under sustained directional flow.

- **`glft-perpetuals-example.ipynb`** — Guéant–Lehalle–Fernandez-Tapia (GLFT) market making
  vs. Avellaneda-Stoikov, backtested on the same real BTCUSDT perpetual order books across
  Binance, OKX, Hyperliquid and Deribit. Part 1 of the Avellaneda-Stoikov Evolution series:
  GLFT's fills were cheaper, but it still lost more than Avellaneda-Stoikov on this session.

- **`cartea-jaimungal-perpetuals-example.ipynb`** — Cartea–Jaimungal market making (a running
  inventory penalty φ·∫q²dt instead of a utility function and a clock) vs. GLFT and
  Avellaneda-Stoikov, on the same real BTCUSDT perpetual order books across Binance, OKX,
  Hyperliquid and Deribit (2026-11-04). Part 2 of the Avellaneda-Stoikov Evolution series:
  with φ mapped from γ, CJ's quotes come out almost identical to GLFT's, and it lost slightly
  less than GLFT on every venue while still losing more than Avellaneda-Stoikov.

Data used by these notebooks comes from Convex Lake's own API — see
[the API docs](https://convexlake.com/docs) for current coverage.
