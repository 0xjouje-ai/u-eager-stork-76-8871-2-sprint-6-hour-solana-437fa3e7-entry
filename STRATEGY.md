# Strategy

## What the dev data says

The kit's dev window (1,222 coins, 24h of pump.fun chain data) shows a clear shape:

- A coin that spikes at all usually does it within ~200 slots of its CreateEvent. The
  median coin's max multiple is only ~1.11x, but the top decile reaches 2.4x+ that early,
  and ~28% of coins touch 1.5x within 500 slots.
- Afterwards the median coin chops sideways near its start price (median price at +500
  slots is ~1.00x of its first trade, at +3000 slots ~0.95x).
- Only 35 of 1,222 coins complete the bonding curve.

So late momentum — buying a coin *after* it has already run — mostly buys the top of
the chop, and a wide trailing stop then bleeds out slowly. (The kit's pilot momentum
baseline scores about −9.4 SOL on this window with a 95% drawdown.)

## What this bot does instead

1. **Enter selective, on flow, not on price alone.** A coin becomes a buy when it is
   300–900 slots old — old enough to have survived the launch dump — and its last 24
   slots show very strong accelerating net SOL inflow (≥ 5 SOL, newer half ≥ older
   half), ≥ 6 buy trades from ≥ 12 distinct wallets, no single wallet over 50% of the
   buy SOL, price up 2–25% over the window and within 4% of the window high, with 3–80
   SOL of real reserves.
2. **One small stake, no adds.** First and only buy 0.06 SOL per coin. In
   mean-reverting chop, pyramiding into a position raised losses and cut the win rate
   (21% → 29% when adds were removed), so adds are disabled.
3. **Give winners room, then bank them.** Sell the whole position on the first of:
   +30% take-profit, a 20% trailing stop once up 15%, a wide −25% stop loss, or 600
   slots held. The flow-fade exit is disabled: cutting on every flow dip whipsawed
   winners away (win rate 12% → 30% with it off). The wide stop is deliberate — the
   selective entry has real signal, and room to breathe lets winners run.
4. **Fee-aware.** Round trips cost ~2.5% plus ~105k lamports of tx fees per order, so
   stakes are sized so the fixed tx fee stays a small share, and buy slippage is left
   wide open — a buy refused for the price moving inside the 2-slot latency costs a
   failed-tx fee and misses the spike anyway.
5. **Guardrail probes.** If fills or distinct coins lag a 6-hour pace, tiny 0.01 SOL
   probe round trips keep the run above the minimum bar (20 coins, 0.01 SOL trips).

## What the sweeps found (dev window, kit sim)

- Kit pilot momentum baseline: −9.39 SOL, 95% drawdown. Reversion: −4.02 SOL.
  Sniper: −0.49 SOL. This bot's first draft: −0.55 SOL.
- Exit tuning alone could not fix a loose entry (all variants −0.4…−0.7 SOL).
- Selectivity helped monotonically: minNetSol 5 + minBuyers 12 + minAge 300 →
  −0.03 SOL; removing adds → win rate 21% → 29%.
- The positive region is broad, not a sharp peak: stop loss 20–30%, take-profit
  20–50%, trailing stop 15–25%, max hold 300–1200 slots all score +0.03…+0.10 SOL
  with the fade exit off. Locked settings sit in its middle: **+0.097 SOL, 15/50
  wins, 0.5% max drawdown, still +0.011 SOL at 2x fees**.
- Caveat: the dev window is one 24h sample and the final window is a fresh 6h.
  These numbers are a robustness check, not a forecast.

Everything is deterministic: no clock, no randomness, insertion-ordered maps only, so
two runs of the bot produce identical action logs.
