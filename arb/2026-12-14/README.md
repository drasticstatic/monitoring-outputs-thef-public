<div align="center">

# Arbitrage observer — 2026-12-14

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--14-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.46 h observed, 5,631 polls, 5,640 candidates, 1 cleared costs, 0 would have fired; 284 chases; best +0.000045 ETH on plucky-hollow-walrus Rowan Quay→Opal Hill at 0.1 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.46 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.99 h |
| Polls · pair samples | 5,631 · 93,059 |
| Pairs watched · pools priced | 17 · 90 |
| Study to date (observed) | **1,203.15 h** of 168 h (716.2%) |
| Study to date (calendar, to the last poll) | 1,207.25 h |
| Heartbeat | last poll Dec 14, 23:59 ET, block 533,440,353 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,640 | 5,640 | 1 | **0** | 0 | +0.000045 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 17:33 ET | plucky-hollow-walrus | Rowan Quay→Opal Hill | +0.1762% | 0.1 ETH | +0.000045 ETH | yes |
| 13:01 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0263% | 0.05 ETH | -0.000004 ETH | no |
| 15:24 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0409% | 0.05 ETH | -0.000007 ETH | no |
| 07:57 ET | lucky-glacial-urchin | Opal Cross→Juniper | +0.0327% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 19:15 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0357% | 0.05 ETH | -0.000007 ETH | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,631 | 0.4580% | 1.8868% | 2.2082% | +0.0420% | +1.1582% | 3,158 | 1,474 |
| sly-prismatic-newt | 5,631 | 0.4562% | 1.3424% | 2.3133% | -0.2720% | +1.0133% | 687 | 163 |
| curious-oblique-egret | 5,631 | 0.2496% | 0.6116% | 1.3195% | +0.2171% | +0.9896% | 5,549 | 1,885 |
| witty-glacial-pangolin | 5,631 | 0.0604% | 0.6651% | 1.1952% | -0.0464% | +0.8452% | 1,678 | 314 |
| curious-umbral-gecko | 5,631 | 0.0794% | 0.1918% | 1.0680% | +0.0579% | +0.6702% | 5,272 | 1 |
| nimble-woolly-zebra | 5,631 | 0.1094% | 0.2465% | 0.3952% | +0.0275% | +0.3202% | 3,751 | 1 |
| plucky-hollow-walrus | 5,631 | 0.0241% | 0.3691% | 1.1961% | -0.0017% | +0.1861% | 2,586 | 0 |
| steady-electric-quokka | 5,631 | 0.1460% | 0.3297% | 0.5189% | -0.2023% | +0.1689% | 735 | 0 |
| lucky-glacial-urchin | 5,631 | 0.0611% | 0.2850% | 0.4661% | -0.0593% | +0.1349% | 563 | 0 |
| sly-saffron-ocelot | 5,631 | 0.0786% | 0.3687% | 0.6821% | -0.5070% | +0.0941% | 84 | 0 |
| lucky-crystalline-narwhal | 5,631 | 0.0240% | 1.1169% | 1.3905% | -0.0561% | +0.0562% | 31 | 0 |
| witty-tangerine-walrus | 5,631 | 0.0032% | 0.0088% | 0.0144% | -0.0084% | +0.0000% | 6 | 0 |
| bold-nebulous-dingo | 2,963 | 0.0625% | 0.2260% | 0.4111% | +0.0000% | +0.0000% | 2,963 | 0 |
| brisk-umbral-bison | 5,631 | 0.0261% | 0.0733% | 0.4473% | -0.0849% | -0.0025% | 0 | 0 |
| curious-lunar-otter | 5,631 | 0.0021% | 0.0066% | 0.0075% | -0.0129% | -0.0096% | 0 | 0 |
| wry-marbled-puffin | 5,631 | 0.5410% | 0.9653% | 1.2880% | -0.5968% | -0.0120% | 0 | 0 |
| vivid-cobalt-marmot | 5,631 | 0.4750% | 0.7294% | 0.8787% | -0.8250% | -0.4213% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **284** opened: 49 closed by a swap, 33 by drift, 202 still open when the budget ran out. Median lifetime **206 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 28 | 207 blocks | 100% | +0.9015% |
| curious-umbral-gecko | Rowan Quay→Juniper | 27 | 208 blocks | 74% | +0.2478% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 26 | 212 blocks | 92% | +0.6585% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 23 | 207 blocks | 100% | +1.0395% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 20 | 180 blocks | 45% | +0.1937% |
| curious-umbral-gecko | Juniper→Rowan Quay | 20 | 203 blocks | 70% | +0.2125% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (142 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 177 | 213 blocks | nothing pays | 0.5 ETH | -0.357758 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 172 | 212 blocks | nothing pays | 0.5 ETH | -0.359377 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 138 | 217 blocks | nothing pays | 0.5 ETH | -0.213245 ETH | — |

## Triangles

Three-pair cycles priced each poll: **48,012** reads across 18 cycles, 29,048 positive after fees; 557 quoted as a round trip, 0 cleared, best quoted net -0.000014 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Juniper | 2,631 | 1,704 | +1.5129% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Opal Cross | 3,201 | 1,544 | +1.4574% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Rowan Quay | 3,573 | 3,571 | +1.1036% |
| Lemur→Zebra→WETH→Lemur | Opal Row → Rowan Quay → Juniper | 2,396 | 2,271 | +0.9834% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Cross | 3,235 | 3,114 | +0.9473% |

## The census

The wider net: 483 pools on the chain read from a public listing at 23:53 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| sly-lunar-tapir | +8.1304% | $398,513 |
| quiet-oblique-ocelot | +0.9766% | $446,410 |
| frisky-electric-gecko | +0.2998% | $133,058 |
| curious-umbral-gecko | +0.1973% | $122,434 |
| merry-electric-gecko | -0.0085% | $155,401 |

## The frontier

Four scouts read public sources only (last run 23:17 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.85% fixed against 7.11% variable (+4.74 pts, $2,813,424 deep); Aave Lemur supplies 3.25%, borrows 4.20%; best basis carry Egret: funding 1.37% − Lemur 3.25% = -1.88 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,622 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.664% with a $41,901 thin leg. Heron ≈ $0.723.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.06 to $1.07727 (+1.63%), deepest on eth at $1.07727. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:00 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 79 ms | 68 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 65 ms | 62 ms | 0 | yes |
| public | 1rpc.io | 72 ms | 140 ms | 9 | yes |
| public | arbitrum.drpc.org | 60 ms | 48 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 16, 01:02 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
