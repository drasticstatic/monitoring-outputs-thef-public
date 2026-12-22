<div align="center">

# Arbitrage observer — 2026-12-19

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--19-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 14.00 h observed, 3,285 polls, 3,363 candidates, 0 cleared costs, 0 would have fired; 162 chases; best -0.000003 ETH on curious-umbral-gecko Juniper→Rowan Quay at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **14.00 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 13.69 h |
| Polls · pair samples | 3,285 · 52,560 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,315.16 h** of 168 h (782.8%) |
| Study to date (calendar, to the last poll) | 1,327.25 h |
| Heartbeat | last poll Dec 19, 23:59 ET, block 534,973,450 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 3,363 | 3,363 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 12:25 ET | curious-umbral-gecko | Juniper→Rowan Quay | +0.1622% | 0.01 ETH | -0.000003 ETH | no |
| 12:25 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0771% | 0.01 ETH | -0.000007 ETH | no |
| 22:48 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0067% | 0.05 ETH | -0.000007 ETH | no |
| 22:21 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.0783% | 0.01 ETH | -0.000008 ETH | no |
| 22:20 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.0783% | 0.01 ETH | -0.000008 ETH | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 3,285 | 0.9917% | 1.8395% | 2.4793% | +0.0337% | +1.4293% | 1,852 | 905 |
| curious-oblique-egret | 3,285 | 0.1595% | 0.5857% | 0.8120% | +0.1380% | +0.7693% | 3,213 | 798 |
| witty-glacial-pangolin | 3,285 | 0.3189% | 0.6124% | 0.9180% | -0.0184% | +0.5680% | 1,528 | 81 |
| plucky-hollow-walrus | 3,285 | 0.0279% | 1.0752% | 1.3422% | +0.0006% | +0.3313% | 1,714 | 1 |
| nimble-woolly-zebra | 3,285 | 0.1019% | 0.2407% | 0.3692% | +0.0180% | +0.2943% | 2,097 | 0 |
| steady-electric-quokka | 3,285 | 0.2097% | 0.4199% | 0.5919% | -0.1077% | +0.2419% | 795 | 0 |
| curious-umbral-gecko | 3,285 | 4.8819% | 30.6700% | 38.2567% | +0.0104% | +0.1622% | 2,412 | 0 |
| sly-prismatic-newt | 3,285 | 0.9364% | 1.2648% | 1.4015% | -0.3636% | +0.1015% | 12 | 0 |
| lucky-glacial-urchin | 3,285 | 0.1588% | 0.3762% | 0.4757% | -0.0434% | +0.0783% | 604 | 0 |
| wry-marbled-puffin | 3,285 | 0.1503% | 1.2090% | 1.2737% | -0.5559% | +0.0461% | 63 | 0 |
| lucky-crystalline-narwhal | 3,285 | 0.0290% | 1.1804% | 1.3456% | -0.0557% | +0.0287% | 14 | 0 |
| sly-saffron-ocelot | 3,285 | 0.0832% | 0.3715% | 0.6023% | -0.5163% | +0.0028% | 4 | 0 |
| witty-tangerine-walrus | 3,285 | 0.0020% | 0.0099% | 0.0121% | -0.0068% | -0.0003% | 0 | 0 |
| brisk-umbral-bison | 3,285 | 0.0220% | 0.0525% | 0.2981% | -0.0882% | -0.0026% | 0 | 0 |
| curious-lunar-otter | 3,285 | 0.0050% | 0.0077% | 0.0077% | -0.0100% | -0.0091% | 0 | 0 |
| vivid-cobalt-marmot | 3,285 | 0.3630% | 0.7718% | 0.8747% | -0.9370% | -0.4253% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **162** opened: 24 closed by a swap, 5 by drift, 133 still open when the budget ran out. Median lifetime **204 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 18 | 204 blocks | 100% | +0.5522% |
| nimble-woolly-zebra | Juniper→Opal Cross | 16 | 203 blocks | 81% | +0.2300% |
| steady-lunar-wombat | Opal Cross→Opal Hill | 15 | 204 blocks | 80% | +1.1653% |
| curious-oblique-egret | Juniper→Opal Quay | 14 | 207 blocks | 79% | +0.7259% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 13 | 209 blocks | 100% | +0.7742% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 12 | 206 blocks | 100% | +0.7693% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (83 runs this day; the last at 23:56 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 203 | 212 blocks | nothing pays | 0.5 ETH | -0.371960 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 190 | 210 blocks | nothing pays | 0.5 ETH | -0.371635 ETH | — |
| curious-umbral-gecko | Rowan Quay→Juniper | 134 | 204 blocks | nothing pays | 0.5 ETH | -0.006035 ETH | — |

## Triangles

Three-pair cycles priced each poll: **26,280** reads across 16 cycles, 15,079 positive after fees; 272 quoted as a round trip, 0 cleared, best quoted net -0.000016 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Hill → Juniper | 1,865 | 1,163 | +0.9174% |
| WETH→Lemur→Zebra→WETH | Rowan Quay → Juniper → Opal Quay | 1,337 | 1,335 | +0.8233% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Opal Quay | 1,948 | 1,943 | +0.8029% |
| Lemur→Zebra→WETH→Lemur | Opal Cross → Opal Quay → Rowan Quay | 1,655 | 1,619 | +0.7426% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Cross | 1,630 | 1,573 | +0.7027% |

## The census

The wider net: 481 pools on the chain read from a public listing at 23:17 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| brisk-umbral-bison | +0.1408% | $171,758 |
| merry-electric-gecko | -0.0037% | $126,178 |
| focused-winsome-zebra | -0.1488% | $407,173 |
| curious-umbral-gecko | -0.1647% | $1,952,622 |
| witty-tangerine-walrus | -0.2369% | $96,603 |

## The frontier

Four scouts read public sources only (last run 23:40 ET):

- **Intents.** Across pays a filler +0.010% to +0.090% per fill on the five corridors, settling in 2–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.42% fixed against 7.27% variable (+4.16 pts, $2,760,857 deep); Aave Lemur supplies 2.55%, borrows 3.73%; best basis carry ETH: funding 1.37% − Lemur 2.55% = -1.19 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,781 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.667% with a $43,785 thin leg. Heron ≈ $0.755.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.07679 to $1.11573 (+3.62%), deepest on eth at $1.07679. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

No wire probe ran this day (it runs nightly at 23:55 ET).

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 21, 01:10 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
