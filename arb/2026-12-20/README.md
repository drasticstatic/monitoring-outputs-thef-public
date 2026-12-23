<div align="center">

# Arbitrage observer — 2026-12-20

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--20-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.55 h observed, 5,748 polls, 4,987 candidates, 2 cleared costs, 0 would have fired; 273 chases; best +0.000057 ETH on plucky-hollow-walrus Rowan Quay→Juniper at 0.1 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.55 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,748 · 91,968 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,339.70 h** of 168 h (797.4%) |
| Study to date (calendar, to the last poll) | 1,351.25 h |
| Heartbeat | last poll Dec 20, 23:59 ET, block 535,265,105 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,987 | 4,987 | 2 | **0** | 0 | +0.000071 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 09:30 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0224% | 0.1 ETH | +0.000057 ETH | yes |
| 09:00 ET | curious-umbral-gecko | Juniper→Opal Quay | +0.0228% | 0.05 ETH | +0.000013 ETH | yes |
| 14:51 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0387% | 0.01 ETH | -0.000002 ETH | no |
| 11:48 ET | lucky-glacial-urchin | Juniper→Rowan Cross | +0.1051% | 0.01 ETH | -0.000006 ETH | no |
| 00:05 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0525% | 0.01 ETH | -0.000007 ETH | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | 5,748 | 0.1779% | 0.5227% | 1.3094% | +0.1576% | +1.2894% | 5,617 | 1,114 |
| steady-lunar-wombat | 5,748 | 0.4992% | 1.8242% | 2.0305% | -0.0204% | +0.9805% | 2,373 | 1,421 |
| witty-glacial-pangolin | 5,748 | 0.0693% | 0.5833% | 1.0831% | -0.0400% | +0.7331% | 2,055 | 121 |
| sly-prismatic-newt | 5,748 | 0.5875% | 1.2944% | 1.9265% | -0.7125% | +0.6265% | 253 | 4 |
| plucky-hollow-walrus | 5,748 | 0.0219% | 0.1020% | 1.3508% | -0.0019% | +0.3408% | 2,499 | 1 |
| nimble-woolly-zebra | 5,748 | 0.0574% | 0.1777% | 0.3721% | -0.0201% | +0.2430% | 1,858 | 0 |
| curious-umbral-gecko | 5,748 | 24.5400% | 117.9929% | 146.9694% | +0.0103% | +0.1435% | 4,266 | 0 |
| steady-electric-quokka | 5,748 | 0.1742% | 0.3497% | 0.4902% | -0.1760% | +0.1402% | 580 | 0 |
| lucky-glacial-urchin | 5,748 | 0.0784% | 0.2966% | 0.4288% | -0.0522% | +0.1051% | 757 | 0 |
| wry-marbled-puffin | 5,748 | 0.1299% | 0.9713% | 1.2495% | -0.4036% | +0.0696% | 120 | 0 |
| lucky-crystalline-narwhal | 5,748 | 0.0294% | 1.1699% | 1.3475% | -0.0558% | +0.0641% | 35 | 0 |
| witty-tangerine-walrus | 5,748 | 0.0022% | 0.0099% | 0.0167% | -0.0062% | -0.0002% | 0 | 0 |
| curious-lunar-otter | 5,748 | 0.0044% | 0.0066% | 0.0067% | -0.0106% | -0.0083% | 0 | 0 |
| brisk-umbral-bison | 5,748 | 0.0218% | 0.0476% | 0.3004% | -0.0871% | -0.0272% | 0 | 0 |
| sly-saffron-ocelot | 5,748 | 0.1089% | 0.3031% | 0.5432% | -0.4899% | -0.0540% | 0 | 0 |
| vivid-cobalt-marmot | 5,748 | 0.5061% | 0.7904% | 0.8975% | -0.7939% | -0.4025% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **273** opened: 37 closed by a swap, 35 by drift, 201 still open when the budget ran out. Median lifetime **198 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Rowan Quay→Opal Quay | 39 | 202 blocks | 97% | +0.5375% |
| curious-oblique-egret | Juniper→Opal Quay | 34 | 204 blocks | 94% | +0.6436% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 33 | 194 blocks | 79% | +0.9903% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 29 | 203 blocks | 83% | +0.6756% |
| curious-oblique-egret | Opal Quay→Juniper | 16 | 197 blocks | 81% | +0.4026% |
| witty-glacial-pangolin | Opal Cross→Opal Row | 13 | 203 blocks | 92% | +0.2673% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:56 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 188 | 212 blocks | nothing pays | 0.5 ETH | -0.371092 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 185 | 210 blocks | nothing pays | 0.5 ETH | -0.370723 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 137 | 211 blocks | nothing pays | 0.5 ETH | -0.101480 ETH | — |

## Triangles

Three-pair cycles priced each poll: **45,984** reads across 16 cycles, 21,318 positive after fees; 495 quoted as a round trip, 0 cleared, best quoted net -0.000015 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Opal Quay | 2,311 | 2,299 | +1.2553% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Rowan Cross | 2,428 | 2,251 | +1.2060% |
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Juniper | 3,407 | 1,801 | +0.9062% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Juniper | 3,239 | 987 | +0.8833% |
| Lemur→Zebra→WETH→Lemur | Opal Row → Opal Quay → Rowan Quay | 3,320 | 3,116 | +0.7695% |

## The census

The wider net: 486 pools on the chain read from a public listing at 23:17 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| curious-oblique-egret | +0.0377% | $262,062 |
| curious-umbral-gecko | +0.0099% | $340,620 |
| merry-electric-gecko | -0.0049% | $123,861 |
| curious-umbral-gecko | -0.0242% | $1,904,381 |
| plucky-hollow-walrus | -0.0791% | $119,920 |

## The frontier

Four scouts read public sources only (last run 23:40 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 2–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.41% fixed against 7.37% variable (+4.04 pts, $2,763,088 deep); Aave Lemur supplies 2.94%, borrows 4.00%; best basis carry ETH: funding 1.37% − Lemur 2.94% = -1.58 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,800 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.667% with a $44,002 thin leg. Heron ≈ $0.757.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 6 pools from $0.97955 to $1.00063 (+2.15%), deepest on cardano at $0.97955. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:04 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 60 ms | 74 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 60 ms | 62 ms | 0 | yes |
| public | 1rpc.io | 80 ms | 324 ms | 0 | yes |
| public | arbitrum.drpc.org | 52 ms | 58 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 22, 01:11 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
