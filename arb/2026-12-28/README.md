<div align="center">

# Arbitrage observer — 2026-12-28

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--28-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.45 h observed, 5,712 polls, 5,192 candidates, 2 cleared costs, 0 would have fired; 278 chases; best +0.000004 ETH on curious-umbral-gecko Opal Cross→Juniper at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.45 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,712 · 91,392 |
| Pairs watched · pools priced | 16 · 86 |
| Study to date (observed) | **1,532.32 h** of 168 h (912.1%) |
| Study to date (calendar, to the last poll) | 1,543.25 h |
| Heartbeat | last poll Dec 28, 23:59 ET, block 537,649,166 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,192 | 5,155 | 2 | **0** | 186 | +0.000006 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 20:11 ET | curious-umbral-gecko | Opal Cross→Juniper | +0.1899% | 0.01 ETH | +0.000004 ETH ($0.01) | yes |
| 20:11 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0669% | 0.05 ETH | +0.000002 ETH ($0.00) | yes |
| 20:11 ET | witty-glacial-pangolin | Opal Cross→Rowan Cross | +0.1941% | 0.01 ETH | -0.000001 ETH ($0.00) | no |
| 15:26 ET | lucky-crystalline-narwhal | Opal Cross→Juniper | +0.1256% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 09:26 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0418% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,712 | 0.6734% | 2.0067% | 2.6101% | -0.0433% | +1.5601% | 2,449 | 1,219 |
| curious-oblique-egret | 5,712 | 0.2204% | 0.5624% | 1.3918% | +0.1978% | +0.7989% | 5,682 | 1,901 |
| nimble-woolly-zebra | 5,712 | 0.1091% | 0.2541% | 0.4513% | +0.0280% | +0.3762% | 3,778 | 4 |
| witty-glacial-pangolin | 5,712 | 0.0494% | 0.4519% | 0.6835% | -0.0535% | +0.3335% | 938 | 1 |
| sly-prismatic-newt | 5,712 | 0.7149% | 1.1995% | 1.6009% | -0.5851% | +0.3009% | 194 | 22 |
| curious-umbral-gecko | 5,712 | 0.0354% | 0.0652% | 1.0544% | +0.0098% | +0.1899% | 4,235 | 0 |
| steady-electric-quokka | 5,712 | 0.1731% | 0.3142% | 0.5332% | -0.1766% | +0.1832% | 491 | 0 |
| lucky-crystalline-narwhal | 5,712 | 0.0470% | 1.1481% | 1.3385% | -0.0401% | +0.1619% | 792 | 0 |
| plucky-hollow-walrus | 5,712 | 0.0186% | 0.0728% | 1.0298% | -0.0044% | +0.1109% | 2,128 | 0 |
| wry-marbled-puffin | 5,712 | 0.1172% | 0.8827% | 1.1930% | -0.3298% | +0.0930% | 11 | 0 |
| lucky-glacial-urchin | 5,712 | 0.0617% | 0.2057% | 0.4129% | -0.0587% | +0.0886% | 601 | 0 |
| curious-lunar-otter | 5,712 | 0.0050% | 0.0123% | 0.0185% | -0.0101% | +0.0035% | 165 | 0 |
| witty-tangerine-walrus | 5,712 | 0.0030% | 0.0094% | 0.0127% | -0.0060% | -0.0010% | 0 | 0 |
| brisk-umbral-bison | 5,712 | 0.0295% | 0.2753% | 1.2225% | -0.0876% | -0.0130% | 0 | 0 |
| sly-saffron-ocelot | 5,712 | 0.1163% | 0.3633% | 0.4552% | -0.4776% | -0.1418% | 0 | 0 |
| vivid-cobalt-marmot | 5,712 | 0.3366% | 0.7252% | 0.7972% | -0.9634% | -0.5028% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **278** opened: 65 closed by a swap, 3 by drift, 210 still open when the budget ran out. Median lifetime **212 blocks** (60.2 s), p90 60.5 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Rowan Quay→Opal Quay | 30 | 213 blocks | 100% | +0.6229% |
| curious-oblique-egret | Juniper→Opal Quay | 28 | 214 blocks | 100% | +0.6386% |
| curious-oblique-egret | Opal Quay→Juniper | 27 | 218 blocks | 96% | +0.6544% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 24 | 214 blocks | 96% | +1.1652% |
| nimble-woolly-zebra | Juniper→Opal Cross | 23 | 206 blocks | 65% | +0.2299% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 22 | 220 blocks | 91% | +0.6559% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (143 runs this day; the last at 23:55 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 192 | 209 blocks | nothing pays | 0.5 ETH | -0.374392 ETH | — |
| curious-oblique-egret | Juniper→Opal Quay | 172 | 213 blocks | nothing pays | 0.5 ETH | -0.079170 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 173 | 208 blocks | nothing pays | 0.5 ETH | -0.375076 ETH | — |

## Triangles

Three-pair cycles priced each poll: **45,688** reads across 16 cycles, 21,988 positive after fees; 493 quoted as a round trip, 0 cleared, best quoted net -0.000011 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Opal Cross → Opal Hill → Opal Quay | 3,425 | 1,841 | +0.8460% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 2,632 | 2,627 | +0.8016% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Rowan Cross | 3,327 | 831 | +0.7735% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Cross | 2,553 | 2,405 | +0.7498% |
| WETH→Lemur→Zebra→WETH | Juniper → Juniper → Opal Quay | 3,079 | 3,079 | +0.7475% |

## The census

The wider net: 481 pools on the chain read from a public listing at 23:46 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| cheeky-cosmic-tapir | +61.0125% | $102,819 |
| plucky-hollow-walrus | +0.0939% | $131,211 |
| curious-umbral-gecko | +0.0591% | $139,283 |
| merry-electric-gecko | -0.0039% | $134,388 |
| focused-winsome-zebra | -0.0137% | $408,274 |

## The frontier

Four scouts read public sources only (last run 23:10 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.56% fixed against 7.91% variable (+1.66 pts, $2,979,966 deep); Aave Lemur supplies 3.23%, borrows 4.19%; best basis carry BTC: funding 1.37% − Lemur 3.23% = -1.86 pts.
- **TON.** 47 Heron pools above $50,000 on two DEXes (52,040 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 2 apart after fees — best focused-paper-walrus +1.380% with a $50,527 thin leg. Heron ≈ $0.710.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Manatee: 6 pools from $1.12754 to $1.1581 (+2.71%), deepest on near at $1.12754. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:03 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 83 ms | 84 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 59 ms | 67 ms | 0 | yes |
| public | 1rpc.io | 762 ms | 982 ms | 5 | yes |
| public | arbitrum.drpc.org | 54 ms | 59 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 30, 01:18 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
