<div align="center">

# Arbitrage observer — 2026-12-04

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--04-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.01 h observed, 5,451 polls, 6,777 candidates, 12 cleared costs, 4 would have fired; 278 chases; best +0.001598 ETH on brisk-umbral-bison Rowan Cross→Opal Cross at 0.1 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.01 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,451 · 92,667 |
| Pairs watched · pools priced | 17 · 89 |
| Study to date (observed) | **954.07 h** of 168 h (567.9%) |
| Study to date (calendar, to the last poll) | 967.25 h |
| Heartbeat | last poll Dec 4, 23:59 ET, block 530,337,877 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 6,777 | 6,697 | 12 | **4** | 400 | +0.002648 ETH | 0.00001208 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 18:07 ET | brisk-umbral-bison | Rowan Cross→Opal Cross | +0.0747% | 0.1 ETH | +0.001598 ETH ($2.21) | yes |
| 18:07 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0165% | 0.5 ETH | +0.000849 ETH ($1.17) | yes |
| 19:05 ET | brisk-umbral-bison | Rowan Cross→Opal Cross | +0.0124% | 0.1 ETH | +0.000110 ETH ($0.16) | yes |
| 18:17 ET | curious-umbral-gecko | Rowan Quay→Opal Quay | +1.2626% | 0.01 ETH | +0.000036 ETH ($0.05) | yes |
| 18:48 ET | brisk-umbral-bison | Rowan Cross→Opal Cross | +0.1620% | 0.05 ETH | +0.000016 ETH ($0.02) | yes |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,451 | 0.8559% | 1.8492% | 5.3517% | +0.0420% | +4.3017% | 3,221 | 1,111 |
| curious-umbral-gecko | 5,451 | 0.0472% | 0.1845% | 3.9581% | +0.0249% | +3.8581% | 4,688 | 100 |
| curious-oblique-egret | 5,451 | 0.3047% | 0.7300% | 3.4244% | +0.2669% | +3.4044% | 5,412 | 2,499 |
| brisk-umbral-bison | 5,451 | 0.0444% | 0.3540% | 3.3647% | -0.0801% | +3.2647% | 273 | 10 |
| sly-prismatic-newt | 5,451 | 0.2168% | 1.3822% | 4.4345% | -0.1576% | +3.2172% | 1,189 | 378 |
| witty-glacial-pangolin | 5,451 | 0.0873% | 0.7073% | 2.6947% | -0.0250% | +2.3447% | 1,951 | 330 |
| nimble-woolly-zebra | 5,451 | 0.1164% | 0.2900% | 2.1425% | +0.0345% | +2.0425% | 3,765 | 98 |
| steady-electric-quokka | 5,451 | 0.1505% | 0.3729% | 1.3379% | -0.2010% | +0.9879% | 656 | 46 |
| sly-saffron-ocelot | 5,451 | 0.1365% | 0.4348% | 1.3835% | -0.4525% | +0.7862% | 83 | 19 |
| lucky-glacial-urchin | 5,451 | 0.0744% | 0.3717% | 1.1134% | -0.0453% | +0.7634% | 810 | 9 |
| plucky-hollow-walrus | 5,451 | 0.0344% | 1.0161% | 1.6524% | +0.0001% | +0.6780% | 2,787 | 12 |
| wry-marbled-puffin | 5,451 | 0.3059% | 1.0251% | 2.3477% | -0.5961% | +0.6388% | 24 | 10 |
| curious-lunar-otter | 5,451 | 0.0061% | 0.3516% | 0.4335% | -0.0091% | +0.4185% | 350 | 298 |
| lucky-crystalline-narwhal | 5,451 | 0.0327% | 1.1777% | 3.2536% | -0.0528% | +0.4048% | 224 | 1 |
| witty-tangerine-walrus | 5,451 | 0.0035% | 0.0180% | 0.0693% | -0.0086% | +0.0508% | 96 | 0 |
| bold-nebulous-dingo | 5,451 | 0.0671% | 0.2928% | 2.8692% | +0.0000% | +0.0000% | 5,451 | 0 |
| vivid-cobalt-marmot | 5,451 | 0.4413% | 0.7577% | 1.1121% | -0.8587% | -0.1879% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **278** opened: 15 closed by a swap, 134 by drift, 129 still open when the budget ran out. Median lifetime **181 blocks** (44.6 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| steady-lunar-wombat | Opal Hill→Opal Cross | 25 | 238 blocks | 80% | +1.5685% |
| curious-oblique-egret | Opal Quay→Juniper | 22 | 237 blocks | 96% | +0.8828% |
| nimble-woolly-zebra | Opal Cross→Juniper | 19 | 102 blocks | 16% | +0.1689% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 19 | 232 blocks | 74% | +0.7171% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 17 | 236 blocks | 94% | +0.7174% |
| nimble-woolly-zebra | Juniper→Opal Cross | 13 | 58 blocks | 8% | +0.2562% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (142 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 190 | 209 blocks | nothing pays | 0.5 ETH | -0.359426 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 170 | 205 blocks | nothing pays | 0.5 ETH | -0.365782 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 146 | 210 blocks | nothing pays | 0.5 ETH | -0.274702 ETH | — |

## Triangles

Three-pair cycles priced each poll: **49,059** reads across 18 cycles, 30,911 positive after fees; 863 quoted as a round trip, 1 cleared, best quoted net +0.000037 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Opal Cross → Opal Hill → Opal Cross | 2,421 | 2,216 | +5.0500% |
| WETH→Falcon→Lemur→WETH | Opal Row → Opal Row → Opal Cross | 3,359 | 706 | +4.6443% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Opal Quay → Juniper | 2,994 | 2,284 | +4.4842% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Opal Quay → Opal Cross | 3,415 | 3,414 | +4.2737% |
| Lemur→WETH→Zebra→Lemur | Juniper → Rowan Quay → Opal Row | 3,331 | 3,294 | +4.2137% |

## The census

The wider net: 494 pools on the chain read from a public listing at 23:41 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| lucky-glacial-urchin | +0.2718% | $141,438 |
| focused-winsome-zebra | +0.0957% | $386,418 |
| curious-umbral-gecko | +0.0751% | $323,075 |
| merry-electric-gecko | +0.0360% | $155,000 |
| plucky-hollow-walrus | +0.0272% | $524,269 |

## The frontier

Four scouts read public sources only (last run 23:56 ET):

- **Intents.** Across pays a filler +0.010% to +0.092% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.40% fixed against 6.97% variable (+4.43 pts, $3,012,809 deep); Aave Lemur supplies 3.64%, borrows 4.41%; best basis carry BTC: funding 1.37% − Lemur 3.64% = -2.27 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,300 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.644% with a $41,095 thin leg. Heron ≈ $0.708.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Manatee: 5 pools from $1.13701 to $1.29171 (+13.61%), deepest on solana at $1.15696. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:56 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 3.79 blocks/s (median block 303 ms); a 15 s poll spans about 50 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 58 ms | 58 ms | 19 | yes |
| public | arb1.arbitrum.io | 68 ms | 68 ms | 22 | yes |
| public | arbitrum-one.publicnode.com | 64 ms | 69 ms | 19 | yes |
| public | 1rpc.io | 252 ms | 5,613 ms | 0 | yes |
| public | arbitrum.drpc.org | 72 ms | 93 ms | 19 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 6, 00:04 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
