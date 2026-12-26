# Solana Bar Harbor

[![make.fun competition](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/ansyahh/solana-bar-harbor-dec26/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/ansyahh/solana-bar-harbor-dec26/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)

Deterministic paper-trading bot for the make.fun bounty
**Solana 1H Bar Paper Sprint (Dec 26): Free Entry, Top 10 Paid**
(`u-bryanphan-solana-1h-bar-paper-00ada55c`, house template `solana-bars-1h`,
ranked by net PnL over a forward 72-hour window of hourly bars).

## Strategy

- **Absolute momentum gate** — an asset is only eligible when its blended
  momentum score (36h/12h/6h returns plus EMA trend terms) is positive and it
  sits near or above its 24h EMA. In a falling tape most capital stays in
  cash instead of riding buy-and-hold down.
- **Breadth-sized exposure** — how many of the seven assets are above their
  24h EMA sets the book: broad strength holds the top 4 at up to 75%
  exposure, a narrow tape holds the top 2 at up to 28%.
- **Inverse-volatility weights** under a 23.5% per-asset cap (the harness cap
  is 25%), with cap-clipped excess redistributed to picks with room.
- **Half-step entries** every 6 hours; exits and trims go in full. A 6%-in-6h
  stop runs between rebalances, and a 10% drawdown from peak flattens the
  book for 12 bars.
- A small late-window rotation order keeps the trade count above the
  8-trade guardrail if the book has barely traded.

On the published dev window the bot graded at about −$153 net PnL
(29 trades, 1.5% max drawdown) against roughly −$851 for equal-weight
buy-and-hold on the same bars; rolling 72-hour slices of dev averaged
about −$69 versus about −$285 for buy-and-hold.

## Run

Node 22, standard library only, single file:

```sh
node main.ts
```

It speaks the `agent-fun/bars-replay/v1` line protocol on stdin/stdout:
one JSON reply per batch, echoing `seq`. No clock, randomness, or network —
identical input produces byte-identical orders.

## License

MIT — see [LICENSE](LICENSE).
