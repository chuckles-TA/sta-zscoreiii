# ZScore III — Design Discussion & Rationale

*Cleaned-up record of the design conversation that led to v001.  Preserved here as a reference for future architectural decisions.*

---

## Origin

The core idea: plot three Z-scores with different lookback windows (long-term, mid-term, short-term) on a single ±3σ grid, alongside volume Z-scores, to surface multi-horizon statistical confluence and divergence in a single pane.

---

## Visual approach considered

### Multi-line standard deviation chart ✅ (adopted)
All three price Z-scores as distinct lines on a shared Y-axis spanning −3σ to +3σ.  Horizontal lines anchor critical thresholds (0, ±1, ±2, ±3).

**Why chosen:** Best for time-series pattern recognition — confluence, divergence, and compression are all immediately readable as spatial relationships between lines.

### Heatmap ribbon strips (deferred)
Three parallel horizontal rows, one per timeframe, with a divergent colour spectrum (deep blue < −2σ, white at 0, deep red > +2σ).

**Why deferred:** Better for snapshot scanning than continuous monitoring.  Could be a useful addition in a future version as a secondary display mode.

### Radar / target plot (rejected)
Bullseye with 0σ at centre and ±3σ as outer ring; the three Z values plotted as a connected path.

**Why rejected:** Single-point-in-time only — loses the temporal dimension entirely.  Not suitable as a primary indicator pane.

---

## Design rules adopted

### Line weight hierarchy
| Timeframe | Weight | Rationale |
|---|---|---|
| Long-term (1000d) | Thick (3) | Macro anchor — should dominate visually |
| Mid-term (200d) | Medium (2) | Cyclical context |
| Short-term (20d) | Thin (1) | Noisy — should recede visually |

### Default colour palette
| Element | Colour | Rationale |
|---|---|---|
| LT price Z | Deep slate (#37474F) | Structural, stable — dark and grounded |
| MT price Z | Purple (#7B1FA2) | Cyclical — distinct from both extremes |
| ST price Z | Coral/red (#E53935) | Action/noise signal — warm and urgent |
| Vol Z positive | Teal (#00897B, 60% transparent) | Doesn't compete with price lines |
| Vol Z negative | Amber (#F57F17, 60% transparent) | Unusual — low volume is notable too |
| BG tint (high vol) | Amber (#FF6F00, 93% transparent) | Subtle warm wash, not a distraction |

### Sigma band shading
| Zone | Colour | Meaning |
|---|---|---|
| 0 – ±1σ | Neutral (no fill) | Normal range |
| ±1 – ±2σ | Soft yellow | Alert — worth watching |
| Beyond ±2σ | Soft red (high) / soft blue (low) | Extreme anomaly |

---

## Volume Z-score design decisions

**Is a volume Z-score meaningful?**  Yes.  It answers: "how statistically unusual is today's volume relative to its own history?"  This is more informative than raw volume because it is directly comparable across different assets, timeframes, and market regimes.

**Three volume Z-scores mirroring the three price lookbacks** were chosen over a single volume Z or an independent lookback, because the symmetry allows direct cross-comparison:  e.g., "is the short-term volume spike also unusual from a long-term structural perspective?"

**Histogram representation:**  Mid-term volume Z used as the representative series for the histogram in v001 (most balanced between noise and lag).  Which volume Z drives the histogram is a candidate input for v002.

**Background tint:**  Triggered when *any* of the three volume Z-scores exceeds the threshold (default 2.0σ) — i.e., the maximum absolute value across all three.  This means even a long-term volume anomaly (which might not be obvious in the histogram) will fire the tint.

---

## Signals to watch for

| Pattern | Description | Visual cue |
|---|---|---|
| **Confluence** | All three price Z lines cross ±2σ simultaneously | Three lines bunched together deep in the shaded zone |
| **Divergence** | ST Z at extreme while LT Z is near 0 or opposite side | Wide spread between thin and thick lines |
| **Compression** | All three lines tightly converging near 0σ | Lines braiding just above/below the zero line — precedes expansion |

---

## Parked for future versions

- Selectable volume Z for histogram (LT / MT / ST / max)
- Show/hide individual volume Z lines (currently only histogram shown)
- Alert conditions: confluence, divergence, compression
- `alertcondition()` hooks for TV alerts
- Multi-symbol comparison mode (security() calls)
- Optional radar/bullseye plot for single-bar snapshot view
