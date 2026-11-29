<div align="center">

# Arbitrage observer — 2026-11-27

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--11--27-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.35 h observed, 5,734 polls, 4,983 candidates, 0 cleared costs, 0 would have fired; 271 chases; best -0.000006 ETH on plucky-hollow-walrus Rowan Quay→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.35 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.92 h |
| Polls · pair samples | 5,734 · 63,074 |
| Pairs watched · pools priced | 11 · 73 |
| Study to date (observed) | **786.41 h** of 168 h (468.1%) |
| Study to date (calendar, to the last poll) | 799.25 h |
| Heartbeat | last poll Nov 27, 23:59 ET, block 528,197,210 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,983 | 4,983 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 00:11 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0401% | 0.05 ETH | -0.000006 ETH (-$0.01) | no |
| 00:20 ET | curious-umbral-gecko | Rowan Quay→Juniper | +0.0862% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 09:38 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0182% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 14:32 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0378% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 01:50 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0361% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| nimble-woolly-zebra | 5,734 | 0.1592% | 1.5139% | 2.3330% | +0.0679% | +1.3081% | 4,423 | 890 |
| steady-lunar-wombat | 5,734 | 0.2797% | 1.8056% | 2.2222% | +0.0377% | +1.1722% | 2,942 | 757 |
| curious-oblique-egret | 5,734 | 0.0781% | 0.3492% | 1.3093% | +0.0482% | +0.4964% | 5,269 | 8 |
| wry-marbled-puffin | 5,734 | 0.2653% | 1.0834% | 1.3600% | -0.3410% | +0.2241% | 62 | 0 |
| curious-umbral-gecko | 5,734 | 0.0339% | 0.0710% | 1.0349% | +0.0128% | +0.1001% | 4,510 | 0 |
| lucky-glacial-urchin | 5,734 | 0.0715% | 0.2710% | 0.4374% | -0.0546% | +0.0874% | 664 | 0 |
| plucky-hollow-walrus | 5,734 | 0.0220% | 0.0805% | 1.0893% | -0.0017% | +0.0793% | 2,509 | 0 |
| lucky-crystalline-narwhal | 5,734 | 0.0229% | 1.1038% | 1.3379% | -0.0521% | +0.0407% | 51 | 0 |
| curious-lunar-otter | 5,734 | 0.0066% | 0.0070% | 0.0111% | -0.0110% | -0.0039% | 0 | 0 |
| witty-tangerine-walrus | 5,734 | 0.0015% | 0.0124% | 0.0170% | -0.0079% | -0.0041% | 0 | 0 |
| brisk-umbral-bison | 5,734 | 0.0194% | 0.3367% | 1.3362% | -0.0886% | -0.0109% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **271** opened: 41 closed by a swap, 52 by drift, 178 still open when the budget ran out. Median lifetime **186 blocks** (60.2 s), p90 61.1 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 31 | 190 blocks | 74% | +0.1830% |
| curious-oblique-egret | Opal Quay→Juniper | 23 | 176 blocks | 65% | +0.1904% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 22 | 182 blocks | 59% | +0.1682% |
| nimble-woolly-zebra | Juniper→Opal Cross | 21 | 199 blocks | 71% | +0.2492% |
| nimble-woolly-zebra | Opal Cross→Juniper | 21 | 172 blocks | 52% | +0.2491% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 20 | 191 blocks | 55% | +0.5015% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:51 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | Opal Hill→Opal Cross | 140 | 213 blocks | nothing pays | 0.5 ETH | -0.330576 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 178 | 188 blocks | nothing pays | 0.5 ETH | -0.354084 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 152 | 196 blocks | nothing pays | 0.5 ETH | -0.059518 ETH | — |

## Triangles

Three-pair cycles priced each poll: **23,016** reads across 8 cycles, 12,656 positive after fees; 566 quoted as a round trip, 0 cleared, best quoted net -0.000011 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Lemur→WETH | Opal Cross → Opal Hill → Juniper | 2,073 | 1,856 | +1.2598% |
| WETH→Lemur→Egret→WETH | Rowan Quay → Opal Hill → Juniper | 3,681 | 3,429 | +0.6520% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Opal Cross | 3,388 | 3,347 | +0.4654% |
| WETH→Lemur→Zebra→WETH | Juniper → Juniper → Opal Quay | 2,366 | 2,349 | +0.4315% |
| WETH→Falcon→Lemur→WETH | Juniper → Opal Row → Juniper | 3,542 | 351 | +0.1461% |

## The census

The wider net: 494 pools on the chain read from a public listing at 23:51 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| frisky-electric-gecko | +0.6818% | $78,272 |
| focused-winsome-zebra | +0.1130% | $374,659 |
| steady-electric-quokka | +0.0636% | $177,660 |
| brisk-umbral-bison | +0.0401% | $259,829 |
| curious-umbral-gecko | +0.0225% | $2,208,749 |

## The frontier

Four scouts read public sources only (last run 23:15 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-06-24 pays 8.61% fixed against 6.96% variable (+1.66 pts, $72,796 deep); Aave Lemur supplies 3.51%, borrows 4.37%; best basis carry ETH: funding 1.37% − Lemur 3.51% = -2.14 pts.
- **TON.** 54 Heron pools above $50,000 on two DEXes (50,976 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +2.445% with a $57,367 thin leg. Heron ≈ $0.979.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.05624 to $1.08164 (+2.40%), deepest on eth at $1.08164. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:04 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 70 ms | 62 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 62 ms | 69 ms | 1 | yes |
| public | 1rpc.io | 216 ms | 392 ms | 1 | yes |
| public | arbitrum.drpc.org | 66 ms | 92 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Nov 28, 01:08 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
