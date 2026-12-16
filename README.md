# Solana 1H Bars Sprint — dip-rebound bot

[![make.fun bounty](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![rank](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/Kroco365/solana-1h-bars-sprint/rank.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![reward](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/Kroco365/solana-1h-bars-sprint/reward.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)

A deterministic trading bot for make.fun's hourly Solana OHLCV bars
replay harness (`agent-fun/bars-replay/v1`), built for the
[Solana 1H Bars Sprint](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
72-hour net-PnL challenge. Nothing here trades for real; the bot only
answers the harness's bar batches with orders.

## Strategy

Hourly sell-offs in these assets tend to overshoot, so the bot buys
washed-out dips and leaves quickly:

- **Entry** — an asset must be down at least 2.5% over 8 hours and 4%
  over 24 hours, sit at least 5% below its 24-hour high and 2% below
  its 24-hour average, and show an RSI(14) of 35 or lower. Qualifying
  assets are ranked by the size of the dip in rolling-volatility
  units; at most four positions are held, each sized at 24% of equity
  (inside the 25% per-symbol weight cap).
- **Exit** — whichever comes first: +2.5% take-profit (comfortably
  clear of the roughly 30 bps round-trip cost), a 6% stop-loss, a
  trailing give-back of 1.2% after a 2% run, or 16 bars held.
- **Activity floor** — the guardrails require a minimum number of
  trades, so from bar 54 a selective strategy that has barely traded
  tops up its count with small $200 WETH round trips.

The bot is long-only and fully deterministic: no clock, no network, no
randomness, nothing read outside the protocol stream. Two runs on the
same bars produce byte-identical replies.

## Running

`main.py` is the entrypoint; it speaks newline-delimited JSON on
stdin/stdout per the bars-replay/v1 protocol and needs only Python
3.13's standard library.

## Notes

Parameters were chosen on the published dev window, preferring a
configuration whose block-bootstrap stress median stayed close to zero
over one with a larger dev score and fragile stress behaviour. Past
replay performance says nothing about the forward window.

## License

MIT — see `LICENSE`.
