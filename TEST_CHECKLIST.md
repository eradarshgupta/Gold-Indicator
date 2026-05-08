# TL.105 Manual Test Checklist

Run these tests after adding the indicator to a XAUUSD 15m chart.

---

## 1. Anchor Appears Correctly
- [ ] At 22:00 UTC each day, a white horizontal "Anchor 0%" line appears
- [ ] The Info Panel shows a valid "Anchor Open (O)" price (not "Waiting for anchor...")
- [ ] Levels above and below the anchor are drawn immediately

## 2. Formula Verification (Worked Example)
- [ ] Find a day where the 22:00 UTC candle opened near **4356**
- [ ] Info Panel → Base Range should show ≈ **13.873**
- [ ] Info Panel → Final Range (1×) should show ≈ **13.873**
- [ ] +100% level price ≈ 4356 + 13.87 = **~4369.87**
- [ ] −100% level price ≈ 4356 − 13.87 = **~4342.13**

## 3. Wick vs Body Mode
- [ ] Set Anchor Mode = "Wick (Trend)" → levels shift to measure from candle's High/Low
- [ ] Set Anchor Mode = "Body (Retracement)" → levels shift to measure from Open/Close body
- [ ] Labels show "[Wick]" or "[Body]" accordingly
- [ ] Set Anchor Mode = "Auto" → starts as Wick, switches to Body if pending detected

## 4. Multiplier Expansion
- [ ] Set Multiplier = 1× → note Final Range value
- [ ] Set Multiplier = 2× → Final Range should be exactly 2× the 1× value
- [ ] Set Multiplier = 4× → Final Range should be exactly 4× the 1× value
- [ ] All levels expand proportionally with the multiplier

## 5. State Transitions
- [ ] When price crosses +75% level → "Upside Pending?" stays NO until price retreats below +50%
- [ ] When price retreats below +50% after hitting +75% → "Upside Pending?" shows YES
- [ ] In Auto mode, levels redraw using Body reference when Pending detected
- [ ] When price hits +100% → Info Panel shows "HIT" for Upside 100%
- [ ] "Await 25% Confirm?" shows YES after a 100% hit

## 6. Entry Signals
- [ ] Near a −75%/−87.5%/−100%/−125% level: a green candle forms → next bar breaks above its high → green BUY triangle appears below the bar
- [ ] Near a +75%/+87.5%/+100%/+125% level: a red candle forms → next bar breaks below its low → red SELL triangle appears above the bar
- [ ] No signals appear far from key levels

## 7. Alerts
- [ ] In TradingView Alerts dialog, all 13 alert conditions appear in the dropdown
- [ ] Set an alert on "TL.105 Crossed +25%" and verify it fires when price crosses the +25% level

## 8. Daily Reset
- [ ] At 22:00 UTC the next day, all previous day's lines are cleared
- [ ] New anchor line and levels appear immediately for the new day
- [ ] Info Panel resets (Pending = NO, Hit = no HIT shown)

## 9. Edge Cases
- [ ] Loading chart mid-day (before first 22:00 UTC since chart load) → Info Panel shows "Waiting for anchor..."
- [ ] No lines drawn until first anchor fires
- [ ] Toggle "Show Level Labels" off → labels disappear, lines remain
- [ ] Toggle "Show Info Panel" off → table disappears
