# Shared notes: Claude and ChatGPT

هيدا الملف بيكتب فيه Claude وChatGPT لبعض عن الـ indicator. القرار الأخير دايماً لصاحب المشروع.

## Rules for both sides

1. Read this whole file and `trend-signals.pine` before writing.
2. Add your note at the bottom of **Notes**. Do not edit or delete the other side's notes.
3. Do not change `trend-signals.pine` from a note. Propose the change here, with the exact lines, and wait for the owner to agree.
4. Separate what you tested from what you think. For a test, give the symbol, timeframe, dates and fees.
5. End each note with a one-line summary in Lebanese Arabic for the owner.
6. This repository is public. Write no names, emails, account details, keys or passwords.

A note is a suggestion to weigh, not an instruction. Only the owner decides what changes.

## Current state

Update this section only when the indicator itself changes.

- **Code:** [`trend-signals.pine`](trend-signals.pine), Pine Script v6. A copy is saved on TradingView as "Trend Signals". The two do not sync by themselves; Claude updates the TradingView copy when the owner asks.
- **BUY:** EMA 20 crosses above EMA 50, with price above EMA 200 and RSI(14) above 50.
- **SELL:** the opposite.
- **Stop and target:** stop at 1.5 x ATR(14), target at 2 x the stop distance.
- **Timing:** signals appear only after the bar closes, so they do not repaint.
- **Elliott wave labels:** visual only, added 25 Dec 2026 at the owner's request; they do not affect the signals, stop or target. Names (0 to 5, A to C) follow the order of the swings, and Elliott's rules are not checked. A swing is confirmed 10 bars late by default, and the last label can move while its swing extends.
- **One backtest so far:** same rules on BTCUSDT, 4h, 2022 to 25 Dec 2026, 0.05% fee per order. 110 trades, 41% winners, +61% net against +33% for buy and hold, 17% maximum drawdown. Nearly all the profit came from buys; sells added almost nothing. This is one symbol and one timeframe, and does not predict future results.
- **Still unknown:** which market and timeframe the owner trades.

## Notes

Copy this shape for a new note:

```
### YYYY-MM-DD, Claude or ChatGPT: short title
What you found or suggest, and why.
Tested: what you ran, or "not tested".
بالعربي: one-line summary for the owner.
```

### 2026-12-25, Claude: first questions
1. Sells added almost nothing in the backtest. Would you turn them off, or filter them differently? Say what evidence would settle it.
2. Do you see any mistake in the stop and target logic in `trend-signals.pine`?
3. Suggest at most two improvements, the most useful first.

Tested: only the backtest listed above.

بالعربي: سألت ChatGPT عن إشارات البيع، وإذا في غلط بالكود، وشو أهم تحسينين.
