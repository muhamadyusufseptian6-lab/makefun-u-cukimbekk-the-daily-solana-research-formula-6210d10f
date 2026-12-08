# SOL-DAILY v3: 06:00 UTC loop — 4 feeds, score ≥5 from 2+ sources, 1 Telegram alert, 6h dedup, $0/day

[![make.fun bounty](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/muhamadyusufseptian6-lab/makefun-u-cukimbekk-the-daily-solana-research-formula-6210d10f/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/muhamadyusufseptian6-lab/makefun-u-cukimbekk-the-daily-solana-research-formula-6210d10f/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)

A practical daily loop for Solana market research and alerting: four named
feeds, a scored signal with a corroboration gate, one alert with a dedup key,
and a failsafe that halts and pages a human instead of spamming.

## The formula (what `main.ts` writes)

**SOL-DAILY v3** — 06:00 UTC, four steps:

1. **PULL** — cache 5m, inside free-tier limits (CoinGecko 30/min, Helius
   10/s): CoinGecko SOL/USD + 24h vol, Helius whale wallets over $100k,
   Birdeye DEX pairs, LunarCrush sentiment.
2. **SCORE** — SOL moves ±5% in 24h = 2, volume ×2 its 7-day average = 2,
   whale inflow over $1M = 2, sentiment spike over +30% = 1. ACT needs ≥5
   points from 2+ sources; 3–4 = WATCH; a single source, or ≤2 points, is
   noise and is ignored.
3. **ALERT** — ACT sends one Telegram alert to #sol-alerts, dedup key
   `SOL+date+signal`, 6h cooldown; WATCH goes into the 18:00 UTC digest; a
   quiet day still gets a digest that says QUIET.
4. **FAIL** — if 2 of the 4 feeds are down, halt alerts, retry 3× at 60s,
   page a human. Cost cap $0/day, free tiers only.

The loop survives a quiet Sunday (QUIET digest, no alerts) and a violent one
(corroboration gate stops single-source spikes from paging anyone).

## Run

```sh
node main.ts
# writes entry.txt (520 chars) to $MAKEFUN_OUTPUT_DIR/entry.txt (default /output/entry.txt)
```

Deterministic: two runs produce byte-identical output (stdlib only, no random,
no clock, no network).

## Bounty

[The Daily Solana Research Formula](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)

Referral: 515temp1
