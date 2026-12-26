<div align="center">

# Arbitrage observer — 2026-12-23

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--23-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.53 h observed, 5,759 polls, 4,992 candidates, 0 cleared costs, 0 would have fired; 275 chases; best -0.000007 ETH on lucky-glacial-urchin Rowan Cross→Juniper at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.53 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,759 · 92,144 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,409.97 h** of 168 h (839.3%) |
| Study to date (calendar, to the last poll) | 1,423.25 h |
| Heartbeat | last poll Dec 23, 23:59 ET, block 536,186,049 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,992 | 4,992 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 09:37 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.1110% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 09:38 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.1110% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 01:35 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0277% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 11:36 ET | plucky-hollow-walrus | Rowan Cross→Rowan Quay | +0.0225% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 17:00 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0243% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,759 | 0.3289% | 1.6611% | 2.0000% | -0.0648% | +0.9500% | 1,655 | 898 |
| curious-oblique-egret | 5,759 | 0.2048% | 0.5326% | 0.8491% | +0.1788% | +0.8291% | 5,726 | 1,536 |
| witty-glacial-pangolin | 5,759 | 0.0498% | 0.4643% | 0.7528% | -0.0519% | +0.4028% | 1,060 | 16 |
| nimble-woolly-zebra | 5,759 | 0.1085% | 0.2549% | 0.3759% | +0.0282% | +0.2975% | 3,758 | 0 |
| steady-electric-quokka | 5,759 | 0.2103% | 0.4240% | 0.5563% | -0.1702% | +0.2063% | 1,057 | 0 |
| curious-umbral-gecko | 5,759 | 0.0354% | 0.0751% | 1.0131% | +0.0102% | +0.1897% | 4,206 | 0 |
| sly-prismatic-newt | 5,759 | 0.6130% | 1.1660% | 1.4802% | -0.6870% | +0.1802% | 82 | 0 |
| lucky-glacial-urchin | 5,759 | 0.0593% | 0.3166% | 0.4594% | -0.0603% | +0.1110% | 585 | 0 |
| plucky-hollow-walrus | 5,759 | 0.0205% | 0.0736% | 1.0008% | -0.0030% | +0.0416% | 2,395 | 0 |
| lucky-crystalline-narwhal | 5,759 | 0.0282% | 1.1578% | 1.3365% | -0.0556% | +0.0299% | 43 | 0 |
| brisk-umbral-bison | 5,759 | 0.0319% | 0.0738% | 1.1903% | -0.0864% | +0.0041% | 1 | 0 |
| sly-saffron-ocelot | 5,759 | 0.1553% | 0.2675% | 0.4161% | -0.4205% | +0.0000% | 3 | 0 |
| witty-tangerine-walrus | 5,759 | 0.0038% | 0.0108% | 0.0223% | -0.0066% | -0.0011% | 0 | 0 |
| curious-lunar-otter | 5,759 | 0.0082% | 0.0119% | 0.0119% | -0.0098% | -0.0031% | 0 | 0 |
| wry-marbled-puffin | 5,759 | 0.2506% | 0.9342% | 1.1583% | -0.6570% | -0.1417% | 0 | 0 |
| vivid-cobalt-marmot | 5,759 | 0.4645% | 0.7300% | 0.8401% | -0.8355% | -0.4599% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **275** opened: 55 closed by a swap, 6 by drift, 214 still open when the budget ran out. Median lifetime **212 blocks** (60.2 s), p90 60.4 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Juniper→Opal Quay | 33 | 220 blocks | 94% | +0.7835% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 30 | 210 blocks | 100% | +1.0526% |
| nimble-woolly-zebra | Juniper→Opal Cross | 27 | 212 blocks | 78% | +0.2062% |
| curious-oblique-egret | Opal Quay→Juniper | 26 | 213 blocks | 85% | +0.6925% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 25 | 215 blocks | 96% | +0.7294% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 22 | 211 blocks | 96% | +0.5183% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:53 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 188 | 214 blocks | nothing pays | 0.5 ETH | -0.371997 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 170 | 211 blocks | nothing pays | 0.5 ETH | -0.371548 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 147 | 213 blocks | nothing pays | 0.5 ETH | -0.093901 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,072** reads across 16 cycles, 21,889 positive after fees; 514 quoted as a round trip, 0 cleared, best quoted net -0.000015 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Opal Quay | 3,434 | 1,655 | +0.8614% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Rowan Quay | 2,691 | 2,690 | +0.8283% |
| WETH→Lemur→Zebra→WETH | Juniper → Juniper → Opal Quay | 3,068 | 3,065 | +0.8206% |
| Lemur→Zebra→WETH→Lemur | Opal Cross → Opal Quay → Rowan Quay | 3,008 | 2,820 | +0.7561% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Cross | 2,751 | 2,577 | +0.7314% |

## The census

The wider net: 486 pools on the chain read from a public listing at 23:54 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| curious-umbral-gecko | +0.1139% | $90,956 |
| focused-winsome-zebra | +0.0424% | $406,710 |
| curious-umbral-gecko | +0.0286% | $345,634 |
| merry-electric-gecko | -0.0077% | $129,870 |
| curious-oblique-egret | -0.0320% | $266,159 |

## The frontier

Four scouts read public sources only (last run 23:18 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.43% fixed against 8.31% variable (+3.12 pts, $2,641,766 deep); Aave Lemur supplies 3.19%, borrows 4.17%; best basis carry BTC: funding 1.37% − Lemur 3.19% = -1.82 pts.
- **TON.** 47 Heron pools above $50,000 on two DEXes (51,905 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.421% with a $41,757 thin leg. Heron ≈ $0.719.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.08521 to $1.09693 (+1.08%), deepest on eth at $1.08521. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 00:44 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 84 ms | 80 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 68 ms | 69 ms | 0 | yes |
| public | 1rpc.io | 100 ms | 645 ms | 6 | yes |
| public | arbitrum.drpc.org | 60 ms | 64 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 25, 01:03 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
