# u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750

[![make.fun · u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750) [![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/shangenb666/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750) [![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/shangenb666/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

## Dip Door Pyramid (balanced)

Broad-demand pyramid-dip bot for the pump.fun paper replay: a coin only gets
through the door with 9+ distinct buyers, 2.5+ SOL of buy flow and 1.0+ SOL
net inflow in 150 slots, no buyer over 35% of flow, creator not dumping, and
price 8–35% below its 2000-slot high. First tranche 0.30 SOL, laddered adds
on deeper dips or pyramided into strength up to 2.0 SOL across 4 main
positions (8.8 SOL max exposure), fifth slot reserved for 0.02 SOL guardrail
probes pacing toward 28 coins. Hard stop −16%, take-profit halves at
+35%/+85%, 24% trailing stop, demand-fade and time exits, entries halted at
15% drawdown and everything exited at 26%. Vetoes: thin reserve, single-buyer
dominance, sell-heavy tape, creator selling, one huge sell, collapsed price.

## How to run

```sh
node main.ts
```

Speaks `agent-fun/replay/v2` on stdin/stdout via the vendored SDK shim
(`vendor/makefun-bot.ts`, copied unchanged from the kit). Deterministic: no
clock, randomness, or environment reads. Node 22.18+; no dependencies.

MIT licensed — see `LICENSE`.
