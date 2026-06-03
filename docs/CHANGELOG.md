# Changelog — ZScore III

All notable changes to this project will be documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

---

## [v001] — 2026-06-03

### Added
- Initial scaffold: Pine Script v6, `overlay=false`
- `zscore()` function — SMA/StdDev based, guards against zero-stdev divide
- Three price Z-score lines (LT/MT/ST) with configurable lookbacks (defaults: 1000/200/20)
- Three mirrored volume Z-scores sharing the same lookback windows
- Volume Z histogram (mid-term, scaleable, semi-transparent)
- Sigma band shading: ±1–2σ yellow, ±2σ+ red/blue
- Background tint triggered when any volume Z ≥ configurable threshold (default 2.0σ)
- All six raw Z-score values exposed in the data window
- Line weight hierarchy: LT=3, MT=2, ST=1
- Input groups: Lookback Windows | Price Z Display | Volume Z Display | Sigma Bands | Volume BG Tint

### Notes
- Volume histogram currently uses mid-term (MT) volume Z as representative series.  Option to select which volume Z drives the histogram is a candidate for v002.
- Parked for future versions: confluence/divergence/compression alert conditions, multi-symbol mode, alert() calls, LT/ST volume Z lines (currently only MT histogram shown).
