# ChipCat Flow — TradingView indicator

ChipCat Flow is your own TradingView script. It is built for the 5-minute Nasdaq futures chart (NQ / MNQ) and runs on any chart. On the chart it shows:

- **A glowing trend ribbon.** It turns green in uptrends and red in downtrends, and colors your candles to match.
- **Five signal sources you can switch on or off:** ribbon flips, gap fills, MACD, RSI(2) and Bollinger band re-entry.
- **An AI confirmation filter.** It is a k-nearest-neighbours classifier that learns from the chart's own recent history and blocks signals it disagrees with.
- **Alternating BUY ✓ / SELL ✕ signals.** They only print when the candle closes, so they don't repaint.
- **Built-in trade management:** an ATR target, an ATR stop, and a stop that moves to breakeven.
- **Filters that stand aside when the market turns dangerous:**
  - scheduled news windows (jobs report, FOMC and your own dates)
  - VIX spikes
  - 10-year yield jumps, which block BUYs (yield drops block SELLs)
  - outsized "shock" candles
- **A market conditions panel** showing status, next event, VIX, the 10Y yield, trend and AI bias.
- **A stats box** that scores every signal after costs: win rate, net points, profit factor, average trade and max drawdown.
- **Alerts** that include the target and stop.

| File | What it is |
|---|---|
| `ChipCatFlow.pine` | The indicator. Put this on your chart. |
| `ChipCatFlow_Strategy.pine` | The same logic as a strategy, for TradingView's **Strategy Tester** (full report and equity curve). |
| `build_strategy.py` | Regenerates the strategy file from the indicator after you edit the indicator. |

> Educational tool, not financial advice. Every signal can lose. Test it before risking money.

---

## Put it on TradingView (2 minutes, free plan works)

1. Open a chart on tradingview.com. Pick `NQ1!` (or `MNQ1!`) and set the timeframe to **5m**.
2. Open **Pine Editor** at the bottom of the screen.
3. Delete what's in the editor. Paste the full contents of `ChipCatFlow.pine` and click **Save** (name it "ChipCat Flow").
4. Click **Add to chart**. The ribbon, signals, panel and stats box appear and update in real time.
5. Change settings with the ⚙ gear icon next to the indicator name on the chart.

**Alerts with target and stop:** click **Alert** (⏰), set Condition to *ChipCat Flow*, then choose **Any alert() function call**. Each alert reads like `BUY NQ1! | TP 30,512.25 | SL 30,470.00 | RSI(2)`. There are also simple BUY / SELL / EXIT conditions you can pick one at a time.

## Test it properly

1. **Stats box.** It scores every historical signal on the current chart after the round-trip cost (setting *Round-trip cost*, default 1.0 point). Check it on each market and timeframe before trusting the script there.
2. **Strategy Tester.** Paste `ChipCatFlow_Strategy.pine` into a new Pine Editor tab and **Add to chart**, then open the **Strategy Tester** tab. You get a full trade list, equity curve, drawdown and profit factor.
   - The defaults trade 1 contract, with $2.50 commission per contract per order and 1 tick of slippage.
   - Change these under ⚙ → *Properties* to match your broker. For MNQ, use about $0.60 commission.
3. **Test on data you didn't tune on.** If you change settings, tune on older history, then check the most recent months without touching anything. Settings that only look good on the data you tuned them on are curve-fit (see Bailey et al. 2014 below).
4. **Bar Replay** (⏪ in the top toolbar) plays the market forward bar by bar, so you can watch signals print the way they would live.
5. **Paper trade** for a few weeks before using real money.

Ways to find out what works on *your* market:
- Switch sources on and off one at a time and compare the stats box.
- Turn the AI filter on and off.
- Turn the HTF trend filter on.

---

## How each part works and the research behind it

None of this guarantees profits. Some components have strong evidence behind them; others are weaker. Each is described honestly below.

**Trend ribbon (13/34 EMA with an ATR flip buffer).** This is trend-following. Time-series momentum has documented persistence across futures markets over 1–12 month horizons (Moskowitz, Ooi & Pedersen, 2012). The intraday evidence is weaker. The flip buffer requires the EMAs to separate by 0.15 ATR before the ribbon changes color, which cuts down whipsaws in sideways markets.

**RSI(2) pullbacks.** Buy when 2-period RSI drops below 10 inside an uptrend; sell above 90 in a downtrend. This is Connors & Alvarez's short-term mean-reversion rule for equity indices (2008). It only works *with* the trend filter, which is why "must agree with ribbon trend" is on by default.

**Bollinger band re-entry.** Price closes outside the 2σ band, then back inside. This is a mean-reversion trigger (Bollinger, 2001), also filtered by trend.

**MACD cross.** The 12/26/9 signal-line cross, in the trend's direction. The academic evidence for MACD on its own is mixed (e.g. Chong & Ng, 2008). Treat it as a timing tool and check it in the stats box.

**Gap fill.** On a regular-hours open that gaps by 0.10–0.60 × daily ATR, the script fades the gap after a reversal candle in the first 30 minutes (6 bars). It stays off on very large, news-driven gaps. Opening-gap fades are widely used by index-futures traders, but published peer-reviewed evidence is thin. Judge it by the stats box.

**AI filter (k-nearest neighbours).** This is real machine learning that runs inside TradingView:
1. Each closed bar is described by 5 normalised features:
   - RSI(14)
   - distance from the 20 EMA in ATRs
   - ADX
   - EMA slope
   - where the close sits in the 20-bar range
2. The script stores the state from 6 bars ago, labelled with whether price went up or down since. It keeps up to 1,500 samples.
3. When a signal fires, the 8 most similar past states vote. Similarity uses Lorentzian distance, which is robust to outliers.
4. A BUY is blocked if the vote is bearish, and a SELL if it's bullish.

The method is the nearest-neighbour classifier (Cover & Hart, 1967). It only ever uses past data. *Min vote margin* makes it stricter.

**News filter.** No signals from 30 minutes before to 90 minutes after scheduled releases. Prices jump and volatility spikes around macro announcements (Andersen, Bollerslev, Diebold & Vega, 2003), and index futures drift ahead of FOMC decisions (Lucca & Moench, 2015). The event dates come from three places:
- **Jobs report:** the script assumes the first Friday at 08:30. That's usually right but not always.
- **FOMC 2026:** the dates are built in.
- **Everything else** (CPI, 2027 FOMC dates, exact NFP dates): paste it under *Extra events*, one per line:
  ```
  2026-12-10 08:30 CPI
  2027-01-08 08:30 NFP
  ```
  TradingView scripts can't read a news feed, so these dates have to be entered by hand.

**VIX and 10Y yield filters.** Signals pause when VIX is 10% above its 20-bar average, or at 30 or above, since VIX tracks expected volatility and market stress (Whaley, 2000). A 5 bp jump in the 10-year yield within an hour blocks BUYs, and a 5 bp drop blocks SELLs. Both filters read completed 15-minute bars of `TVC:VIX` and `TVC:US10Y`.

**Shock candles.** A candle more than 3× ATR (usually an unscheduled headline) pauses signals for 6 bars.

**Trade management.** The stop is 1.5 ATR and the target 2.0 ATR. The stop moves to breakeven once the trade is 1 ATR in profit. An open trade closes at the 16:00 session end. If a stop and target are both inside the same bar, the stats count the stop (the conservative choice).

**No repainting.** Signals and trades are only decided on closed bars. Every higher-timeframe or other-symbol value is the previous *completed* bar's.

## References

- Andersen, T., Bollerslev, T., Diebold, F. & Vega, C. (2003). Micro Effects of Macro Announcements: Real-Time Price Discovery in Foreign Exchange. *American Economic Review* 93(1).
- Bailey, D., Borwein, J., López de Prado, M. & Zhu, Q. (2014). Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance. *Notices of the AMS* 61(5).
- Bollinger, J. (2001). *Bollinger on Bollinger Bands*. McGraw-Hill.
- Chong, T. & Ng, W. (2008). Technical analysis and the London stock exchange: testing the MACD and RSI rules using the FT30. *Applied Economics Letters* 15(14).
- Connors, L. & Alvarez, C. (2008). *Short Term Trading Strategies That Work*. TradingMarkets.
- Cover, T. & Hart, P. (1967). Nearest neighbor pattern classification. *IEEE Transactions on Information Theory* 13(1).
- Lucca, D. & Moench, E. (2015). The Pre-FOMC Announcement Drift. *Journal of Finance* 70(1).
- Moskowitz, T., Ooi, Y. H. & Pedersen, L. H. (2012). Time series momentum. *Journal of Financial Economics* 104(2).
- Park, C.-H. & Irwin, S. (2007). What do we know about the profitability of technical analysis? *Journal of Economic Surveys* 21(4).
- Whaley, R. (2000). The Investor Fear Gauge. *Journal of Portfolio Management* 26(3).

## Editing

Edit `ChipCatFlow.pine`, then run `python3 build_strategy.py` to regenerate the strategy version.
