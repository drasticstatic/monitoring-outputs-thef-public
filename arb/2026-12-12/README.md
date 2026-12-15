<div align="center">

# Arbitrage observer — 2026-12-12

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--12-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.51 h observed, 5,752 polls, 5,564 candidates, 0 cleared costs, 0 would have fired; 286 chases; best -0.000005 ETH on lucky-glacial-urchin Rowan Cross→Juniper at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.51 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.99 h |
| Polls · pair samples | 5,752 · 97,784 |
| Pairs watched · pools priced | 17 · 81 |
| Study to date (observed) | **1,154.29 h** of 168 h (687.1%) |
| Study to date (calendar, to the last poll) | 1,159.25 h |
| Heartbeat | last poll Dec 12, 23:59 ET, block 532,857,943 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,564 | 5,564 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 10:54 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.1220% | 0.01 ETH | -0.000005 ETH (-$0.01) | no |
| 05:34 ET | curious-umbral-gecko | Juniper→Opal Quay | +0.0984% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 09:57 ET | lucky-crystalline-narwhal | Opal Cross→Juniper | +0.0627% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 14:14 ET | plucky-hollow-walrus | Rowan Cross→Rowan Quay | +0.0039% | 0.05 ETH | -0.000009 ETH (-$0.01) | no |
| 16:40 ET | lucky-glacial-urchin | Opal Cross→Juniper | +0.0361% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,752 | 0.3170% | 1.8987% | 2.3772% | +0.0455% | +1.3272% | 3,318 | 1,248 |
| curious-oblique-egret | 5,752 | 0.1840% | 0.4555% | 1.3291% | +0.1568% | +0.7874% | 5,721 | 771 |
| sly-prismatic-newt | 5,752 | 0.1922% | 1.3534% | 1.6708% | -0.1756% | +0.6208% | 1,204 | 318 |
| witty-glacial-pangolin | 5,752 | 0.0672% | 0.5877% | 0.9328% | -0.0476% | +0.5828% | 1,791 | 107 |
| nimble-woolly-zebra | 5,752 | 0.1063% | 0.2501% | 0.3883% | +0.0237% | +0.2883% | 3,580 | 0 |
| steady-electric-quokka | 5,752 | 0.1538% | 0.3387% | 0.5327% | -0.1960% | +0.1827% | 465 | 0 |
| curious-umbral-gecko | 5,752 | 0.0527% | 0.1246% | 1.0703% | +0.0317% | +0.1768% | 5,272 | 0 |
| lucky-glacial-urchin | 5,752 | 0.0614% | 0.3434% | 0.4073% | -0.0594% | +0.1220% | 613 | 0 |
| lucky-crystalline-narwhal | 5,752 | 0.0286% | 1.1601% | 1.3417% | -0.0562% | +0.0627% | 57 | 0 |
| plucky-hollow-walrus | 5,752 | 0.0179% | 0.0753% | 1.0592% | -0.0039% | +0.0492% | 2,215 | 0 |
| wry-marbled-puffin | 5,752 | 0.4323% | 0.8450% | 1.3333% | -0.6065% | +0.0333% | 12 | 0 |
| bold-nebulous-dingo | 5,752 | 0.0707% | 0.3785% | 0.6460% | +0.0000% | +0.0000% | 5,752 | 0 |
| witty-tangerine-walrus | 5,752 | 0.0025% | 0.0108% | 0.0146% | -0.0076% | -0.0037% | 0 | 0 |
| curious-lunar-otter | 5,752 | 0.0058% | 0.0082% | 0.0082% | -0.0105% | -0.0088% | 0 | 0 |
| brisk-umbral-bison | 5,752 | 0.0262% | 0.3109% | 0.3932% | -0.0851% | -0.0266% | 0 | 0 |
| sly-saffron-ocelot | 5,752 | 0.0646% | 0.2097% | 0.2363% | -0.4999% | -0.3259% | 0 | 0 |
| vivid-cobalt-marmot | 5,752 | 0.6029% | 0.7932% | 0.7932% | -0.6971% | -0.5068% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **286** opened: 25 closed by a swap, 41 by drift, 220 still open when the budget ran out. Median lifetime **196 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Juniper→Opal Quay | 29 | 200 blocks | 100% | +0.3386% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 25 | 199 blocks | 88% | +0.4360% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 22 | 209 blocks | 100% | +1.4475% |
| curious-oblique-egret | Opal Quay→Juniper | 21 | 197 blocks | 95% | +0.6781% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 20 | 190 blocks | 65% | +0.1368% |
| nimble-woolly-zebra | Juniper→Opal Cross | 19 | 184 blocks | 68% | +0.2508% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 168 | 220 blocks | nothing pays | 0.5 ETH | -0.361119 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 164 | 223 blocks | nothing pays | 0.5 ETH | -0.361793 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 155 | 220 blocks | nothing pays | 0.5 ETH | -0.119709 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,768** reads across 18 cycles, 31,741 positive after fees; 456 quoted as a round trip, 0 cleared, best quoted net -0.000020 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Opal Quay | 3,327 | 3,120 | +0.9404% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Rowan Cross | 3,497 | 3,028 | +0.8030% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Row | 2,952 | 2,802 | +0.7934% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 2,489 | 2,489 | +0.7817% |
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Cross → Juniper | 2,425 | 2,269 | +0.7395% |

## The census

The wider net: 482 pools on the chain read from a public listing at 23:41 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| cheeky-cosmic-tapir | +46.2955% | $97,374 |
| jolly-glacial-urchin | +40.8888% | $144,364 |
| quiet-oblique-ocelot | +1.7801% | $446,410 |
| frisky-nebulous-jackal | +1.4392% | $316,978 |
| frisky-electric-gecko | +0.5275% | $53,994 |

## The frontier

Four scouts read public sources only (last run 23:05 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.56% fixed against 7.14% variable (+4.42 pts, $2,893,625 deep); Aave Lemur supplies 3.19%, borrows 4.17%; best basis carry SOL: funding 1.37% − Lemur 3.19% = -1.82 pts.
- **TON.** 49 Heron pools above $50,000 on two DEXes (51,559 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.650% with a $45,337 thin leg. Heron ≈ $0.778.
- **Tokenised treasuries.** 4 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.07727 to $1.09205 (+1.37%), deepest on eth at $1.07727. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:04 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 64 ms | 128 ms | 4 | yes |
| public | arbitrum-one.publicnode.com | 67 ms | 72 ms | 1 | yes |
| public | 1rpc.io | 86 ms | 468 ms | 2 | yes |
| public | arbitrum.drpc.org | 115 ms | 68 ms | 1 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 14, 01:10 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
