<div align="center">

# Arbitrage observer — 2026-12-22

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--22-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.44 h observed, 5,760 polls, 5,792 candidates, 1 cleared costs, 0 would have fired; 288 chases; best +0.000004 ETH on plucky-hollow-walrus Rowan Cross→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.44 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,760 · 92,160 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,385.44 h** of 168 h (824.7%) |
| Study to date (calendar, to the last poll) | 1,399.25 h |
| Heartbeat | last poll Dec 22, 23:59 ET, block 535,881,462 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,792 | 5,792 | 1 | **0** | 0 | +0.000004 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 03:53 ET | plucky-hollow-walrus | Rowan Cross→Juniper | +0.0310% | 0.05 ETH | +0.000004 ETH ($0.01) | yes |
| 22:52 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0261% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 00:38 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0837% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |
| 00:39 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0837% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |
| 00:41 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0837% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,760 | 1.1327% | 1.9576% | 2.4712% | +0.0827% | +1.4212% | 3,065 | 1,707 |
| curious-oblique-egret | 5,760 | 0.2318% | 0.6394% | 1.4374% | +0.2073% | +1.0022% | 5,591 | 1,834 |
| witty-glacial-pangolin | 5,760 | 0.0853% | 0.5298% | 0.8903% | -0.0326% | +0.5403% | 1,895 | 108 |
| nimble-woolly-zebra | 5,760 | 0.1132% | 0.2511% | 0.4224% | +0.0296% | +0.3476% | 3,948 | 6 |
| curious-umbral-gecko | 5,760 | 0.0506% | 0.1427% | 1.0653% | +0.0264% | +0.2727% | 4,919 | 0 |
| plucky-hollow-walrus | 5,760 | 0.0226% | 1.0231% | 1.3689% | -0.0019% | +0.2660% | 2,574 | 0 |
| sly-prismatic-newt | 5,760 | 0.7314% | 1.2855% | 1.5229% | -0.5686% | +0.2229% | 285 | 0 |
| steady-electric-quokka | 5,760 | 0.1792% | 0.3957% | 0.5376% | -0.1770% | +0.1876% | 825 | 0 |
| wry-marbled-puffin | 5,760 | 0.2562% | 0.9489% | 1.2351% | -0.3565% | +0.1351% | 11 | 0 |
| lucky-glacial-urchin | 5,760 | 0.0776% | 0.3525% | 0.4718% | -0.0521% | +0.0939% | 765 | 0 |
| lucky-crystalline-narwhal | 5,760 | 0.0283% | 1.1635% | 1.3293% | -0.0573% | +0.0503% | 41 | 0 |
| brisk-umbral-bison | 5,760 | 0.0253% | 1.0765% | 1.2830% | -0.0873% | +0.0077% | 2 | 0 |
| curious-lunar-otter | 5,760 | 0.0053% | 0.0078% | 0.0140% | -0.0097% | -0.0010% | 0 | 0 |
| witty-tangerine-walrus | 5,760 | 0.0021% | 0.0104% | 0.0225% | -0.0077% | -0.0014% | 0 | 0 |
| sly-saffron-ocelot | 5,760 | 0.1388% | 0.2713% | 0.5001% | -0.4509% | -0.0969% | 0 | 0 |
| vivid-cobalt-marmot | 5,760 | 0.4942% | 0.7694% | 0.8970% | -0.8058% | -0.4030% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **288** opened: 77 closed by a swap, 8 by drift, 203 still open when the budget ran out. Median lifetime **213 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| steady-lunar-wombat | Opal Hill→Opal Cross | 41 | 217 blocks | 85% | +1.2839% |
| curious-oblique-egret | Opal Quay→Juniper | 29 | 223 blocks | 86% | +0.9203% |
| curious-oblique-egret | Juniper→Opal Quay | 25 | 215 blocks | 88% | +0.6770% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 22 | 218 blocks | 86% | +0.8375% |
| nimble-woolly-zebra | Juniper→Opal Cross | 22 | 141 blocks | 32% | +0.2505% |
| curious-umbral-gecko | Rowan Quay→Juniper | 18 | 191 blocks | 50% | +0.1615% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:53 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 193 | 213 blocks | nothing pays | 0.5 ETH | -0.371801 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 177 | 211 blocks | nothing pays | 0.5 ETH | -0.371418 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 139 | 212 blocks | nothing pays | 0.5 ETH | -0.095838 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,080** reads across 16 cycles, 25,716 positive after fees; 568 quoted as a round trip, 0 cleared, best quoted net -0.000016 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 3,276 | 3,275 | +1.0062% |
| Lemur→WETH→Zebra→Lemur | Juniper → Opal Quay → Opal Cross | 3,179 | 3,054 | +0.9609% |
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Hill → Juniper | 2,334 | 1,093 | +0.8400% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Juniper | 3,639 | 1,725 | +0.8090% |
| WETH→Lemur→Zebra→WETH | Juniper → Juniper → Opal Quay | 2,484 | 2,483 | +0.7709% |

## The census

The wider net: 490 pools on the chain read from a public listing at 23:54 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| jolly-saffron-wombat | +199.2828% | $811,218 |
| jolly-glacial-urchin | +74.3278% | $152,839 |
| cheeky-cosmic-tapir | +33.4191% | $120,986 |
| steady-lunar-wombat | +0.0019% | $74,745 |
| merry-electric-gecko | -0.0041% | $130,559 |

## The frontier

Four scouts read public sources only (last run 23:18 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 2–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 12.78% fixed against 7.55% variable (+5.23 pts, $2,760,458 deep); Aave Lemur supplies 3.05%, borrows 4.07%; best basis carry BTC: funding 1.37% − Lemur 3.05% = -1.69 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,880 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.421% with a $41,765 thin leg. Heron ≈ $0.718.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 6 pools from $0.99884 to $1.01107 (+1.22%), deepest on eth at $0.99884. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:03 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 71 ms | 65 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 64 ms | 71 ms | 0 | yes |
| public | 1rpc.io | 103 ms | 585 ms | 2 | yes |
| public | arbitrum.drpc.org | 61 ms | 55 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 24, 01:05 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
