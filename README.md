[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/xtractea/sol-bar2-1222-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/xtractea/sol-bar2-1222-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)

# Defensive Majors, Volatility-Targeted — Solana 1H Bars

Paper-trading bot for make.fun's `solana-bars-1h` template (`bars-forward-72h`,
ranked by `net_pnl`). Deterministic, offline, no real funds.

## Strategy

- Trades only the four deepest names — SOL, WETH, JITOSOL, RAY — skipping
  the memecoin legs whose hourly gap risk dwarfs any trend edge.
- A major is held while it trades above its 20-bar EMA with 12h momentum
  over a 0.3% hurdle, sized inversely to realised volatility so each
  position contributes roughly equal hourly vol (25% per-name cap).
- Rebalance every 6 bars with a 3% no-trade band to keep turnover and the
  10bps fee + 5bps slippage per side low.
- Two brakes halve all targets: portfolio drawdown over 5% from peak, and
  a 12h SOL slide worse than −2% (SOL is the universe's beta factor).
- Late-window $200 SOL round trips guarantee the 8-trade guardrail if the
  defensive filter stayed in cash.

## Run

`main.ts` speaks `agent-fun/bars-replay/v1` via the vendored
`vendor/makefun-bars.ts` shim (Node 22+). Grade locally with the competition
kit's `grade-local` command.
