<div align="center">

# Arbitrage observer — 2026-12-10

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--10-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.55 h observed, 5,725 polls, 5,865 candidates, 1 cleared costs, 0 would have fired; 288 chases; best +0.000029 ETH on plucky-hollow-walrus Juniper→Rowan Quay at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.55 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.91 h |
| Polls · pair samples | 5,725 · 97,324 |
| Pairs watched · pools priced | 17 · 81 |
| Study to date (observed) | **1,105.25 h** of 168 h (657.9%) |
| Study to date (calendar, to the last poll) | 1,111.25 h |
| Heartbeat | last poll Dec 10, 23:59 ET, block 532,257,125 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,865 | 5,865 | 1 | **0** | 0 | +0.000029 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 08:30 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0081% | 0.05 ETH | +0.000029 ETH ($0.04) | yes |
| 21:36 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0391% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 09:39 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0389% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 04:37 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0389% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 22:30 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0388% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,725 | 0.9390% | 1.8692% | 2.5078% | +0.0565% | +1.4578% | 3,732 | 1,824 |
| witty-glacial-pangolin | 5,725 | 0.0793% | 1.2007% | 1.7143% | -0.0337% | +1.3643% | 2,111 | 899 |
| curious-oblique-egret | 5,725 | 0.2229% | 0.5791% | 1.1766% | +0.1890% | +0.9745% | 5,673 | 1,765 |
| sly-prismatic-newt | 5,725 | 0.1708% | 1.2451% | 1.7298% | -0.1848% | +0.6798% | 757 | 87 |
| nimble-woolly-zebra | 5,725 | 0.1043% | 0.2446% | 0.3779% | +0.0259% | +0.2987% | 3,729 | 0 |
| curious-umbral-gecko | 5,725 | 0.0585% | 0.1330% | 1.0215% | +0.0370% | +0.2672% | 5,207 | 0 |
| steady-electric-quokka | 5,725 | 0.1139% | 0.3394% | 0.5043% | -0.1983% | +0.1543% | 889 | 0 |
| plucky-hollow-walrus | 5,725 | 0.0241% | 0.0877% | 1.0665% | -0.0024% | +0.1007% | 2,503 | 0 |
| lucky-glacial-urchin | 5,725 | 0.0408% | 0.3008% | 0.4573% | -0.0601% | +0.0740% | 271 | 0 |
| lucky-crystalline-narwhal | 5,725 | 0.0254% | 1.1557% | 1.3627% | -0.0550% | +0.0675% | 36 | 0 |
| brisk-umbral-bison | 5,725 | 0.0258% | 0.3114% | 0.4402% | -0.0860% | +0.0026% | 2 | 0 |
| witty-tangerine-walrus | 5,725 | 0.0017% | 0.0075% | 0.0128% | -0.0081% | +0.0000% | 73 | 0 |
| bold-nebulous-dingo | 5,724 | 0.0829% | 0.2820% | 0.4866% | +0.0000% | +0.0000% | 5,724 | 0 |
| curious-lunar-otter | 5,725 | 0.0053% | 0.0072% | 0.0088% | -0.0098% | -0.0075% | 0 | 0 |
| wry-marbled-puffin | 5,725 | 0.4793% | 0.9410% | 1.2559% | -0.5605% | -0.0441% | 0 | 0 |
| sly-saffron-ocelot | 5,725 | 0.1483% | 0.2935% | 0.4811% | -0.4256% | -0.1021% | 0 | 0 |
| vivid-cobalt-marmot | 5,725 | 0.4190% | 0.7373% | 0.8189% | -0.8810% | -0.4811% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **288** opened: 54 closed by a swap, 42 by drift, 192 still open when the budget ran out. Median lifetime **210 blocks** (60.2 s), p90 60.6 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 30 | 217 blocks | 87% | +0.8389% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 29 | 218 blocks | 100% | +1.4578% |
| curious-umbral-gecko | Rowan Quay→Juniper | 26 | 170 blocks | 39% | +0.2394% |
| curious-oblique-egret | Juniper→Opal Quay | 22 | 234 blocks | 91% | +0.5273% |
| curious-oblique-egret | Opal Quay→Juniper | 21 | 213 blocks | 86% | +0.6454% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 21 | 219 blocks | 86% | +0.5560% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 166 | 226 blocks | nothing pays | 0.5 ETH | -0.360257 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 166 | 227 blocks | nothing pays | 0.5 ETH | -0.361115 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 146 | 230 blocks | nothing pays | 0.5 ETH | -0.322344 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,705** reads across 18 cycles, 31,864 positive after fees; 546 quoted as a round trip, 0 cleared, best quoted net -0.000009 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| Lemur→Zebra→WETH→Lemur | Opal Row → Rowan Quay → Rowan Quay | 2,898 | 2,715 | +1.4394% |
| Lemur→Zebra→Lemur→Lemur | Opal Row → Juniper → Opal Cross | 3,515 | 1,518 | +1.3696% |
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Cross → Juniper | 2,993 | 2,733 | +0.9723% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Opal Quay | 3,215 | 3,215 | +0.9178% |
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Opal Quay | 2,752 | 2,478 | +0.8903% |

## The census

The wider net: 491 pools on the chain read from a public listing at 23:41 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| quiet-oblique-ocelot | +0.9049% | $446,410 |
| focused-winsome-zebra | +0.2968% | $393,703 |
| nimble-woolly-zebra | +0.0991% | $105,213 |
| brisk-umbral-bison | +0.0089% | $186,649 |
| merry-electric-gecko | +0.0048% | $126,848 |

## The frontier

Four scouts read public sources only (last run 23:05 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.67% fixed against 7.16% variable (+4.50 pts, $2,876,612 deep); Aave Lemur supplies 3.06%, borrows 4.08%; best basis carry ETH: funding 1.37% − Lemur 3.06% = -1.69 pts.
- **TON.** 47 Heron pools above $50,000 on two DEXes (51,487 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.630% with a $42,956 thin leg. Heron ≈ $0.740.
- **Tokenised treasuries.** 4 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 6 pools from $0.99433 to $1.01387 (+1.97%), deepest on eth at $1.01387. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 00:58 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 67 ms | 78 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 59 ms | 63 ms | 0 | yes |
| public | 1rpc.io | 69 ms | 196 ms | 7 | yes |
| public | arbitrum.drpc.org | 53 ms | 62 ms | 1 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 11, 01:16 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
