# sta-zscoreiii

**ZScore III** — Multi-Timeframe Z-Score Confluence Indicator for TradingView (Pine Script v6).

Part of the `sta-*` suite of custom technical analysis tools by [chuckles-TA](https://github.com/chuckles-TA).

---

## What it does

Plots **three price Z-scores** and **three mirrored volume Z-scores** on a unified **±3σ grid** in a separate pane.  The three lookback windows (long-term, mid-term, short-term) are user-configurable with defaults of 1000 / 200 / 20 bars.

The goal is to surface **multi-horizon statistical confluence** — moments where short-term velocity, cyclical context, and structural baseline all align (or diverge) simultaneously.

### Key signals to watch for

| Pattern | Description |
|---|---|
| **Confluence** | All three price Z lines cross ±2σ together — multi-year structural move confirmed by short-term velocity |
| **Divergence** | ST Z at +3σ while LT Z sits near −1.5σ — overextended short-term rally inside a structural bear |
| **Compression** | All three lines converging near 0σ — low volatility across all horizons, often precedes expansion |

---

## Visual layout

- **Sigma band shading** — neutral 0–±1σ | soft yellow ±1–±2σ | soft red/blue beyond ±2σ
- **Price Z lines** — thick (LT) / medium (MT) / thin (ST) with distinct colours
- **Volume Z histogram** — mid-term volume Z, scaled (default 40%) so it doesn't compete with price lines
- **Background tint** — warm colour when any volume Z exceeds a configurable threshold (default 2σ)
- **Data window** — all six raw Z-score values exposed for tooltips/alerts

---

## Inputs

| Group | Input | Default | Notes |
|---|---|---|---|
| Lookback Windows | Long-Term | 1000 bars | Macro/structural |
| Lookback Windows | Mid-Term | 200 bars | Cyclical/swing |
| Lookback Windows | Short-Term | 20 bars | Immediate momentum |
| Price Z Display | Source | `close` | Any price source |
| Price Z Display | Show LT/MT/ST | all on | Individual toggles |
| Volume Z Display | Show histogram | on | Mid-term vol Z, scaled |
| Volume Z Display | Histogram scale | 0.4 | 40% of full ±3σ height |
| Volume Background | Enable tint | on | |
| Volume Background | Trigger threshold | 2.0σ | Any vol Z ≥ this → tint |

---

## File

```
pine/ZScoreIII.pine
```

Single canonical file — git history is the version history.  Change log maintained in [`docs/CHANGELOG.md`](docs/CHANGELOG.md).

---

## Companion indicators

- [`sta-zscore`](https://github.com/chuckles-TA/sta-zscore) — ZScore Oscillator (single-timeframe, histogram-based)
- MercATRCHG — ATR-based companion volatility indicator

---

## ⚠️ Apophenia warning

Z-score confluence patterns are statistically descriptive, not predictive.  Any apparent signal — however compelling — is a hypothesis requiring independent confirmation, not a trading instruction.  Markets can remain in extreme Z-score territory far longer than any model suggests they should.

---

## Licence

MIT
