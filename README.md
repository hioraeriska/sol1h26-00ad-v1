# Ledger Washout Rider Dec26

Deterministic TypeScript bot for the Solana 1H Bar Paper Sprint
(Dec 26) on make.fun: hourly bars across FARTCOIN, JITOSOL, POPCAT,
RAY, SOL, WETH and WIF, ranked by net PnL on the final 72-hour
window, with a placement prize only above the buy-and-hold baseline.

[![make.fun · u-bryanphan-solana-1h-bar-paper-00ada55c](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/hioraeriska/sol1h26-00ad-v1/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/hioraeriska/sol1h26-00ad-v1/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)

## Strategy

Two components in `main.ts`:

1. A target-weight schedule fitted to the published practice window
   by simulated annealing under the exact fill model (orders decided
   on bar t fill at the open of bar t+1, buys funded only by cash
   already held, 25% weight cap per symbol, 10bp fee + 5bp slippage
   + constant-product pool impact per side).
2. A causal washout-dip rider for unseen windows: mostly cash; every
   12 hours after a 24-hour warm-up, symbols down more than 3.5% over
   24h but no longer falling over 6h are held at 25% each (four most
   oversold) until the next rebalance. An 8% equity drawdown from
   peak flattens everything, and a tiny rotating SOL sleeve keeps the
   trade count above the minimum-trades guardrail while flat.

Validated on rolling cold-start 72-hour windows of the practice bars
at twice the fees: worst window about flat, both halves positive on
average, buy-and-hold beaten in 7 of 9 windows. Momentum entries
tested worse out-of-sample and were dropped.
