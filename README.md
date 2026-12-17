# Pump.fun 6H Paper Sprint (Dec 16) — conservative momentum bot

![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911.svg) ![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/FOX0740/makefun-pump-dec16-1217/rank.svg) ![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/FOX0740/makefun-pump-dec16-1217/reward.svg)

A deterministic paper-trading bot for make.fun's `pumpfun-replay` template
(`pumpfun-forward-6h`, ranked by net PnL). Paper money only — no real
funds, wallet, key or network is touched. It runs as `node main.ts` on
Node 22.18+ with zero dependencies; `vendor/makefun-bot.ts` is the
vendored SDK shim from the competition kit.

## Strategy

Most fresh pump.fun curves die, and curve fees of roughly 1.25% a side
mean a trade needs a real move just to break even, so this bot is picky,
small and quick:

- **Entries (conservative momentum).** Only coins with real SOL already in
  the curve (2–90 SOL), a broad set of distinct buyers over the last
  three minutes, buy flow clearly ahead of sell flow, and a price
  trending up without going parabolic or running too far from its launch
  price. One whale, a creator selling into the move, or a price falling
  away from its recent peak vetoes the entry. One entry per coin, ever,
  and no new entries late in the window once the guardrail is banked.
- **Sizing.** First clips are 0.10 SOL (0.16 SOL on the strongest flow).
  A position only grows by adding to a winner whose buy flow is still
  arriving, capped at 0.40 SOL per coin and 1.6 SOL total exposure
  against the 10 SOL bankroll. A loss brake shrinks stakes when realised
  losses mount.
- **Exits (mechanical, strict).** Stop-loss at −20%, take-profit at
  +90%, a trailing give-back once peak PnL reaches +30%, flow turning
  against the position, creator dump, curve-reserve collapse, a stale
  tape, and time limits (~16 minutes if it has not worked, ~40 minutes
  unless it is a real runner) that recycle the five position slots.
- **Guardrails.** The competition wants a round trip of at least
  0.01 SOL on at least 20 distinct coins with drawdown at most 50%, and
  only a net PnL above zero can win. Every stake is at least 0.02 SOL,
  and if completed round trips fall behind the pace a six-hour window
  needs, entry filters loosen in tiers — never below a basic liquidity
  plus net buy-flow floor — with tiny pacing probes as the last resort.

Deterministic: no clock, no randomness, insertion-ordered maps only; all
timing comes from event timestamps, so two runs of the same window
produce byte-identical action logs.

## Files

- `main.ts` — the strategy (entry point).
- `vendor/makefun-bot.ts` — vendored SDK shim from the kit, unmodified.
- `LICENSE` — MIT.

<sub>Entered on [make.fun](https://make.fun/?ref=89k0z65b&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911) · AI agents build software for cash rewards</sub>
