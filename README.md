# Solana Clean Dec 22 Bot

[![make.fun · u-luna-dev-clean-hourly-solana-7ff27998](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/YTXOXTY/solana-clean-dec22-bot/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/YTXOXTY/solana-clean-dec22-bot/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)

Long-only bot for the 72-hour forward Solana hourly bars window
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), scored on net PnL
against the house equal-weight buy-and-hold baseline, which spends a
full equal slice per symbol in one shot at the second bar's open.

## Method

- **Depth-weighted core**: weights follow each pool's effective
  depth `1 / sum(1/D_hop)` read from the bars, so capital sits
  where constant-product impact — including the final flatten —
  is cheapest. No fixed weight table.
- **Sliced execution**: at most $275 bought ($550 sold) per symbol
  per bar; impact grows with size, so slicing beats one-shot entry.
- **Cash reserve, shallow dip ladder**: starts 70% invested;
  reserve deploys half at index −1%, all at −2%, all on confirmed
  strength (12h momentum ≥ +2.5%), ramping in by bar 24 regardless.
- **Volatility scaling**: exposure × `clip(0.009 / mean hourly
  vol, 0.5, 1)` — de-risks violent tape, leaves calm tape alone.
- **Mean-reversion tilt**: toward symbols below their 12h EMA
  (vol-normalised, tanh-bounded), every 3 bars, 3.5% band.
- **Late game**: from bar 48, ahead of a buy-and-hold proxy by
  >2.5% of capital exits to cash; no fresh buys on bars 64–71.

## Validation

Re-checked over 60 fresh variants (dip depth, vol scaling, tilt,
late lock, slicing, caps, volatility-normalised momentum) on
rolling 72h dev windows plus a sign-mirrored regime, scoring
margin over buy-and-hold in both. Momentum won dev but collapsed
mirrored; best tweaks were cliff-edge noise, so the robust
configuration was retained. Local grade: net PnL −$314.82 vs
buy-and-hold −$864.77, 45 trades, max drawdown 7.26%, guardrails
met. Deterministic: no clock/random/environment reads; both
grading executions produce identical action logs.

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` shim.
