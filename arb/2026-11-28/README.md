<div align="center">

# Arbitrage observer — 2026-11-28

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--11--28-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.37 h observed, 5,745 polls, 5,198 candidates, 0 cleared costs, 0 would have fired; 278 chases; best -0.000005 ETH on plucky-hollow-walrus Rowan Quay→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.37 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,745 · 63,195 |
| Pairs watched · pools priced | 11 · 73 |
| Study to date (observed) | **810.78 h** of 168 h (482.6%) |
| Study to date (calendar, to the last poll) | 823.25 h |
| Heartbeat | last poll Nov 28, 23:59 ET, block 528,463,024 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,198 | 5,198 | 0 | **0** | 0 | — | 0.000012 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 21:38 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0425% | 0.05 ETH | -0.000005 ETH (-$0.01) | no |
| 09:19 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0369% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 10:35 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.0447% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 10:37 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.0991% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 10:36 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.0991% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,745 | 0.4310% | 2.0029% | 2.4182% | +0.0433% | +1.3682% | 3,579 | 983 |
| nimble-woolly-zebra | 5,745 | 1.1593% | 1.9578% | 2.3093% | +0.1475% | +1.2849% | 4,919 | 2,107 |
| curious-oblique-egret | 5,745 | 0.1065% | 0.3779% | 1.1302% | +0.0820% | +0.6748% | 5,676 | 363 |
| curious-umbral-gecko | 5,745 | 0.0342% | 0.0717% | 1.0163% | +0.0135% | +0.1464% | 4,617 | 0 |
| plucky-hollow-walrus | 5,745 | 0.0193% | 0.0814% | 1.1302% | -0.0035% | +0.1212% | 2,422 | 0 |
| lucky-glacial-urchin | 5,745 | 0.0730% | 0.3086% | 0.4012% | -0.0455% | +0.0991% | 951 | 0 |
| lucky-crystalline-narwhal | 5,745 | 0.0214% | 1.0934% | 1.3216% | -0.0495% | +0.0402% | 46 | 0 |
| witty-tangerine-walrus | 5,745 | 0.0017% | 0.0097% | 0.0157% | -0.0073% | +0.0008% | 37 | 0 |
| curious-lunar-otter | 5,745 | 0.0056% | 0.0073% | 0.0085% | -0.0095% | -0.0076% | 0 | 0 |
| brisk-umbral-bison | 5,745 | 0.0206% | 0.2557% | 1.2730% | -0.0889% | -0.0205% | 0 | 0 |
| wry-marbled-puffin | 5,745 | 0.3519% | 0.8927% | 1.2343% | -0.5907% | -0.0657% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **278** opened: 33 closed by a swap, 20 by drift, 225 still open when the budget ran out. Median lifetime **183 blocks** (60.2 s), p90 60.9 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 34 | 191 blocks | 100% | +0.3727% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 32 | 190 blocks | 88% | +1.2455% |
| nimble-woolly-zebra | Opal Hill→Juniper | 28 | 193 blocks | 100% | +1.1713% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 25 | 182 blocks | 88% | +0.4873% |
| nimble-woolly-zebra | Juniper→Opal Cross | 21 | 184 blocks | 76% | +0.2586% |
| curious-oblique-egret | Juniper→Opal Quay | 19 | 183 blocks | 84% | +0.3796% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 177 | 186 blocks | nothing pays | 0.5 ETH | -0.365013 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 141 | 201 blocks | nothing pays | 0.5 ETH | -0.331561 ETH | — |
| curious-oblique-egret | Opal Quay→Juniper | 152 | 191 blocks | nothing pays | 0.5 ETH | -0.364994 ETH | — |

## Triangles

Three-pair cycles priced each poll: **22,976** reads across 8 cycles, 12,703 positive after fees; 403 quoted as a round trip, 0 cleared, best quoted net -0.000015 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Lemur→WETH | Juniper → Opal Hill → Rowan Quay | 4,143 | 3,946 | +1.2840% |
| WETH→Lemur→Zebra→WETH | Rowan Quay → Juniper → Opal Quay | 2,464 | 2,462 | +0.6386% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Rowan Quay | 3,280 | 3,280 | +0.6247% |
| WETH→Lemur→Egret→WETH | Rowan Quay → Opal Cross → Juniper | 1,601 | 1,440 | +0.2808% |
| WETH→Lemur→Falcon→WETH | Rowan Quay → Opal Row → Rowan Cross | 3,029 | 201 | +0.1510% |

## The census

The wider net: 491 pools on the chain read from a public listing at 23:52 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| lucky-crystalline-narwhal | +0.1868% | $83,380 |
| witty-tangerine-walrus | +0.0734% | $110,758 |
| brisk-umbral-bison | +0.0613% | $375,165 |
| curious-oblique-egret | +0.0461% | $256,522 |
| merry-electric-gecko | -0.0039% | $455,863 |

## The frontier

Four scouts read public sources only (last run 23:15 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 8.98% fixed against 6.87% variable (+2.11 pts, $3,700,022 deep); Aave Lemur supplies 4.18%, borrows 5.03%; best basis carry Egret: funding 1.37% − Lemur 4.18% = -2.81 pts.
- **TON.** 54 Heron pools above $50,000 on two DEXes (51,032 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +2.445% with a $55,774 thin leg. Heron ≈ $0.951.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.04984 to $1.08165 (+3.03%), deepest on eth at $1.08165. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:00 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 72 ms | 88 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 63 ms | 78 ms | 0 | yes |
| public | 1rpc.io | 117 ms | 341 ms | 2 | yes |
| public | arbitrum.drpc.org | 69 ms | 90 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Nov 30, 01:13 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
