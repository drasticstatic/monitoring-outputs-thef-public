<div align="center">

# Arbitrage observer — 2026-12-25

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--25-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.51 h observed, 5,754 polls, 5,344 candidates, 0 cleared costs, 0 would have fired; 273 chases; best -0.000007 ETH on curious-oblique-egret Opal Cross→Juniper at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.51 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,754 · 92,060 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,458.94 h** of 168 h (868.4%) |
| Study to date (calendar, to the last poll) | 1,471.25 h |
| Heartbeat | last poll Dec 25, 23:59 ET, block 536,779,948 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,344 | 5,344 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 05:35 ET | curious-oblique-egret | Opal Cross→Juniper | +0.0699% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 06:48 ET | curious-umbral-gecko | Rowan Quay→Juniper | +0.0707% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 04:58 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0423% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 05:29 ET | plucky-hollow-walrus | Rowan Cross→Rowan Quay | +0.0226% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 00:17 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0237% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,754 | 0.1664% | 1.6556% | 1.9868% | +0.0063% | +0.9368% | 3,078 | 948 |
| curious-oblique-egret | 5,753 | 0.2177% | 0.5974% | 0.8764% | +0.1845% | +0.8564% | 5,742 | 1,714 |
| witty-glacial-pangolin | 5,754 | 0.0715% | 0.4793% | 0.7068% | -0.0378% | +0.3568% | 1,424 | 5 |
| nimble-woolly-zebra | 5,754 | 0.0991% | 0.2347% | 0.3739% | +0.0176% | +0.2994% | 3,430 | 0 |
| steady-electric-quokka | 5,754 | 0.1779% | 0.3584% | 0.5614% | -0.1739% | +0.2114% | 1,042 | 0 |
| sly-prismatic-newt | 5,754 | 0.8216% | 1.2741% | 1.4515% | -0.4784% | +0.1515% | 228 | 0 |
| curious-umbral-gecko | 5,753 | 0.0366% | 0.0653% | 1.0302% | +0.0126% | +0.0948% | 4,445 | 0 |
| lucky-glacial-urchin | 5,754 | 0.0605% | 0.2802% | 0.4040% | -0.0597% | +0.0815% | 460 | 0 |
| plucky-hollow-walrus | 5,753 | 0.0216% | 0.0761% | 1.0070% | -0.0025% | +0.0472% | 2,480 | 0 |
| lucky-crystalline-narwhal | 5,753 | 0.0264% | 1.1076% | 1.3296% | -0.0568% | +0.0299% | 38 | 0 |
| sly-saffron-ocelot | 5,754 | 0.1074% | 0.2708% | 0.6066% | -0.4871% | +0.0197% | 1 | 0 |
| witty-tangerine-walrus | 5,754 | 0.0034% | 0.0116% | 0.0159% | -0.0059% | +0.0034% | 1 | 0 |
| brisk-umbral-bison | 5,754 | 0.0345% | 0.2781% | 1.2482% | -0.0831% | -0.0036% | 0 | 0 |
| curious-lunar-otter | 5,754 | 0.0040% | 0.0048% | 0.0055% | -0.0110% | -0.0095% | 0 | 0 |
| wry-marbled-puffin | 5,754 | 0.1154% | 0.8102% | 1.0453% | -0.3716% | -0.0808% | 0 | 0 |
| vivid-cobalt-marmot | 5,754 | 0.4192% | 0.7088% | 0.7737% | -0.8808% | -0.5263% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **273** opened: 32 closed by a swap, 32 by drift, 209 still open when the budget ran out. Median lifetime **199 blocks** (60.2 s), p90 60.4 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| nimble-woolly-zebra | Juniper→Opal Cross | 28 | 199 blocks | 68% | +0.3292% |
| curious-oblique-egret | Juniper→Opal Quay | 28 | 203 blocks | 100% | +0.7028% |
| steady-lunar-wombat | Opal Cross→Opal Hill | 27 | 201 blocks | 78% | +0.8397% |
| curious-oblique-egret | Opal Quay→Juniper | 21 | 198 blocks | 95% | +0.7059% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 21 | 196 blocks | 95% | +0.8907% |
| nimble-woolly-zebra | Opal Cross→Juniper | 20 | 198 blocks | 70% | +0.2035% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:53 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Juniper→Opal Quay | 172 | 209 blocks | nothing pays | 0.5 ETH | -0.081889 ETH | — |
| curious-oblique-egret | Opal Quay→Juniper | 164 | 211 blocks | nothing pays | 0.5 ETH | -0.372976 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 157 | 210 blocks | nothing pays | 0.5 ETH | -0.087192 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,032** reads across 16 cycles, 23,590 positive after fees; 511 quoted as a round trip, 0 cleared, best quoted net -0.000010 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Zebra→Lemur→WETH | Opal Quay → Opal Quay → Rowan Quay | 3,087 | 3,087 | +0.8371% |
| WETH→Lemur→Zebra→WETH | Rowan Quay → Juniper → Opal Quay | 2,667 | 2,667 | +0.7683% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Cross | 3,289 | 3,196 | +0.7598% |
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Hill → Juniper | 3,028 | 1,673 | +0.7470% |
| Lemur→Zebra→WETH→Lemur | Rowan Cross → Opal Quay → Rowan Quay | 2,465 | 2,408 | +0.7336% |

## The census

The wider net: 480 pools on the chain read from a public listing at 23:54 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| focused-winsome-zebra | +0.2026% | $408,496 |
| brisk-umbral-bison | +0.0663% | $147,582 |
| nimble-woolly-zebra | +0.0126% | $104,822 |
| merry-electric-gecko | -0.0041% | $135,131 |
| plucky-hollow-walrus | -0.0391% | $130,178 |

## The frontier

Four scouts read public sources only (last run 23:18 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 10.26% fixed against 8.44% variable (+1.82 pts, $2,856,983 deep); Aave Lemur supplies 3.35%, borrows 4.27%; best basis carry Egret: funding 1.37% − Lemur 3.35% = -1.98 pts.
- **TON.** 47 Heron pools above $50,000 on two DEXes (51,975 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 2 apart after fees — best focused-paper-walrus +1.516% with a $51,431 thin leg. Heron ≈ $0.723.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Manatee: 6 pools from $1.1534 to $1.21992 (+5.77%), deepest on near at $1.21992. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 00:53 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 72 ms | 65 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 67 ms | 60 ms | 0 | yes |
| public | 1rpc.io | 72 ms | 340 ms | 2 | yes |
| public | arbitrum.drpc.org | 44 ms | 52 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 27, 01:08 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
