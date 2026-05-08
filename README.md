# TL.105 Perfect Entry Formula

TradingView Pine Script v5 indicator implementing the TL.105 Gold Trading Strategy.

---

## How to Add to TradingView

1. Open TradingView → Pine Editor (bottom panel)
2. Delete any existing code
3. Paste the full contents of `tl105_perfect_entry_formula.pine`
4. Click **Save** → give it a name
5. Click **Add to chart**
6. Recommended symbol: **XAUUSD** | Recommended timeframe: **5m or 15m**

---

## Input Reference

### Formula
| Input | Default | Purpose |
|---|---|---|
| TL Coefficient | 0.105 | The namesake constant. Do not change unless experimenting. |
| Range Multiplier | 1× | 1× = normal day, 2× = elevated volatility, 4× = extreme volatility |

### Anchor
| Input | Default | Purpose |
|---|---|---|
| Anchor Detection Method | Daily Session Break | How the 3:30 AM IST (22:00 UTC) candle is identified. "Daily Session Break" is best for XAUUSD on TradingView. "Fixed Time 22:00 UTC" is a manual fallback. |
| Anchor Mode | Auto | Wick: levels from the anchor candle's High/Low (use during trending/target phase). Body: levels from Open/Close body (use during retracement). Auto: switches automatically based on state. |

### Levels — Visibility
Toggle each level band (±25%, ±50%, ±75%, ±87.5%, ±100%, ±125%) on or off.

### Levels — Colors
Color pickers for each level. Upside 100% and Downside 100% have separate colors (default lime/red).

### Entry Signals
| Input | Default | Purpose |
|---|---|---|
| Show Entry Signals | true | Show BUY/SELL triangles |
| Entry Proximity (points) | 1.0 | Max distance from price to a key level to arm the entry signal |

### Display
| Input | Default | Purpose |
|---|---|---|
| Show Info Panel | true | Top-right dashboard table |
| Show Level Labels | true | Price labels at right edge of each level |
| Extend Lines To Right | true | Lines extend to chart's right edge |

---

## Reading the Info Panel

| Field | Meaning |
|---|---|
| Anchor Open (O) | The open price of today's 3:30 AM IST candle |
| Base Range | Raw range before multiplier (≈ 13.87 when O ≈ 4356) |
| Multiplier | Active multiplier setting |
| Final Range | Base Range × Multiplier — the working range for all levels |
| Anchor Mode | Which reference point is active (Wick or Body) |
| Upside 100% | The +100% target price, shows "HIT" once reached |
| Downside 100% | The −100% target price, shows "HIT" once reached |
| Upside Pending? | YES = price broke 75% upside but retreated below 50% |
| Downside Pending? | YES = price broke 75% downside but retreated above 50% |
| Await 25% Confirm? | YES = structure completed, waiting for 25% rule confirmation |

---

## Recommended Chart Settings

- **Symbol:** XAUUSD
- **Timeframe:** 5m or 15m for entries; 1H for context
- **Session breaks:** Chart Settings → Events → enable "Session breaks" to see the daily anchor visually
- **Theme:** Dark theme recommended (labels and lines are designed for dark backgrounds)

---

## Disclaimer

This indicator is an analytical tool for educational and informational purposes only. It does **not** constitute financial advice. Trading involves significant risk of loss. Always conduct your own research and consult a qualified financial advisor before making any trading decisions.
