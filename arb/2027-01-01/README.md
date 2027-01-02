<div align="center">

# Arbitrage observer — 2027-01-01

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2027--01--01-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.00 h observed, 5,683 polls, 5,673 candidates, 0 cleared costs, 0 would have fired; 280 chases; best -0.000007 ETH on curious-umbral-gecko Rowan Quay→Juniper at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.00 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.91 h |
| Polls · pair samples | 5,683 · 90,928 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,624.66 h** of 168 h (967.1%) |
| Study to date (calendar, to the last poll) | 1,639.25 h |
| Heartbeat | last poll Jan 1, 23:59 ET, block 538,854,716 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,673 | 5,673 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 03:50 ET | curious-umbral-gecko | Rowan Quay→Juniper | +0.0704% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 12:21 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0612% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 07:48 ET | curious-oblique-egret | Rowan Quay→Opal Cross | +0.2008% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 12:23 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0926% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 01:09 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0603% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,683 | 0.3200% | 1.6393% | 2.3102% | -0.0062% | +1.2602% | 2,707 | 699 |
| curious-oblique-egret | 5,683 | 0.2026% | 0.6095% | 1.2743% | +0.1748% | +0.8076% | 5,653 | 1,510 |
| curious-umbral-gecko | 5,683 | 78.5983% | 126.8631% | 137.4706% | +0.0121% | +0.6977% | 4,460 | 1 |
| sly-prismatic-newt | 5,683 | 0.6284% | 1.1726% | 1.7006% | -0.6716% | +0.4006% | 90 | 9 |
| nimble-woolly-zebra | 5,683 | 0.1403% | 0.2764% | 0.4274% | +0.0653% | +0.3532% | 4,720 | 12 |
| lucky-crystalline-narwhal | 5,683 | 0.0652% | 1.1415% | 1.4047% | -0.0283% | +0.2387% | 1,522 | 0 |
| wry-marbled-puffin | 5,683 | 0.1632% | 1.0479% | 1.3027% | -0.2954% | +0.1894% | 228 | 0 |
| lucky-glacial-urchin | 5,683 | 0.0647% | 0.3436% | 0.4970% | -0.0571% | +0.0933% | 548 | 0 |
| witty-glacial-pangolin | 5,683 | 0.0394% | 0.3209% | 0.4366% | -0.0664% | +0.0866% | 207 | 0 |
| plucky-hollow-walrus | 5,683 | 0.0282% | 0.0745% | 1.0500% | +0.0038% | +0.0656% | 3,287 | 0 |
| sly-saffron-ocelot | 5,683 | 0.1241% | 0.4662% | 0.6453% | -0.4594% | +0.0545% | 28 | 0 |
| steady-electric-quokka | 5,683 | 0.1332% | 0.2688% | 0.3656% | -0.2486% | +0.0000% | 131 | 0 |
| witty-tangerine-walrus | 5,683 | 0.0018% | 0.0094% | 0.0111% | -0.0060% | -0.0019% | 0 | 0 |
| brisk-umbral-bison | 5,683 | 0.0287% | 0.0625% | 0.3144% | -0.0895% | -0.0079% | 0 | 0 |
| curious-lunar-otter | 5,683 | 0.0056% | 0.0060% | 0.0075% | -0.0094% | -0.0089% | 0 | 0 |
| vivid-cobalt-marmot | 5,683 | 0.4899% | 0.7689% | 0.8353% | -0.8101% | -0.4647% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **280** opened: 9 closed by a swap, 60 by drift, 211 still open when the budget ran out. Median lifetime **203 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Juniper→Opal Quay | 22 | 209 blocks | 96% | +0.8861% |
| nimble-woolly-zebra | Juniper→Opal Cross | 22 | 207 blocks | 73% | +0.3534% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 21 | 209 blocks | 100% | +0.6874% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 20 | 207 blocks | 90% | +1.2602% |
| curious-oblique-egret | Opal Quay→Juniper | 19 | 200 blocks | 100% | +0.4690% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 18 | 205 blocks | 94% | +0.6715% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:59 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 188 | 209 blocks | nothing pays | 0.5 ETH | -0.372414 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 170 | 209 blocks | nothing pays | 0.5 ETH | -0.372464 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 176 | 213 blocks | nothing pays | 0.5 ETH | -0.316778 ETH | — |

## Triangles

Three-pair cycles priced each poll: **45,624** reads across 16 cycles, 22,018 positive after fees; 508 quoted as a round trip, 0 cleared, best quoted net -0.000007 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Opal Cross → Opal Hill → Rowan Quay | 2,854 | 1,175 | +1.0162% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Juniper | 2,992 | 778 | +0.9985% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 3,271 | 3,270 | +0.8089% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Cross | 3,478 | 3,364 | +0.7456% |
| WETH→Lemur→Zebra→WETH | Opal Quay → Juniper → Opal Quay | 2,432 | 2,432 | +0.7290% |

## The census

The wider net: 487 pools on the chain read from a public listing at 23:51 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| cheeky-cosmic-tapir | +67.7041% | $100,449 |
| candid-tidal-salmon | +65.0625% | $114,307 |
| brisk-umbral-bison | +0.0388% | $143,914 |
| merry-electric-gecko | -0.0067% | $128,420 |
| lucky-crystalline-narwhal | -0.0800% | $85,603 |

## The frontier

Four scouts read public sources only (last run 23:55 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.59% fixed against 6.74% variable (+2.85 pts, $2,976,246 deep); Aave Lemur supplies 3.54%, borrows 4.39%; best basis carry Copper: funding 1.37% − Lemur 3.54% = -2.17 pts.
- **TON.** 46 Heron pools above $50,000 on two DEXes (52,119 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 1 apart after fees — best vivid-cobalt-tapir +5.527% with a $41,523 thin leg. Heron ≈ $0.672.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 6 pools from $0.98829 to $1.00633 (+1.83%), deepest on eth at $1.00096. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:55 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 2.82 blocks/s (median block 305 ms); a 15 s poll spans about 49 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 61 ms | 64 ms | 0 | yes |
| public | arb1.arbitrum.io | 75 ms | 66 ms | 1 | yes |
| public | arbitrum-one.publicnode.com | 68 ms | 93 ms | 0 | yes |
| public | 1rpc.io | 373 ms | 593 ms | 3 | yes |
| public | arbitrum.drpc.org | 63 ms | 60 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Jan 2, 00:03 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
