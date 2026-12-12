<div align="center">

# Arbitrage observer — 2026-12-09

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--09-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.53 h observed, 5,757 polls, 6,442 candidates, 1 cleared costs, 0 would have fired; 286 chases; best +0.000045 ETH on brisk-umbral-bison Opal Cross→Rowan Cross at 0.1 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.53 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,757 · 97,869 |
| Pairs watched · pools priced | 17 · 81 |
| Study to date (observed) | **1,080.71 h** of 168 h (643.3%) |
| Study to date (calendar, to the last poll) | 1,087.25 h |
| Heartbeat | last poll Dec 9, 23:59 ET, block 531,945,569 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 6,442 | 6,426 | 1 | **0** | 80 | +0.000045 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 02:08 ET | brisk-umbral-bison | Opal Cross→Rowan Cross | +0.0089% | 0.1 ETH | +0.000045 ETH ($0.06) | yes |
| 14:00 ET | witty-glacial-pangolin | Rowan Cross→Opal Cross | +0.0246% | 0.01 ETH | -0.000005 ETH (-$0.01) | no |
| 14:47 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0379% | 0.05 ETH | -0.000005 ETH (-$0.01) | no |
| 22:27 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0416% | 0.05 ETH | -0.000006 ETH (-$0.01) | no |
| 05:22 ET | curious-umbral-gecko | Opal Quay→Juniper | +0.0561% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| witty-glacial-pangolin | 5,757 | 0.3756% | 0.9846% | 1.8007% | +0.0313% | +1.4507% | 3,282 | 1,782 |
| curious-oblique-egret | 5,757 | 0.2165% | 0.6496% | 1.3130% | +0.1785% | +1.0197% | 5,712 | 1,617 |
| steady-lunar-wombat | 5,757 | 0.4552% | 1.6768% | 2.0124% | +0.0511% | +0.9624% | 3,373 | 1,205 |
| sly-prismatic-newt | 5,757 | 0.2133% | 1.2348% | 1.7522% | -0.1613% | +0.7022% | 861 | 104 |
| nimble-woolly-zebra | 5,757 | 0.0999% | 0.2343% | 0.3900% | +0.0213% | +0.2969% | 3,704 | 0 |
| curious-umbral-gecko | 5,757 | 0.0496% | 0.1288% | 1.1053% | +0.0281% | +0.2268% | 4,918 | 0 |
| steady-electric-quokka | 5,757 | 0.1498% | 0.3046% | 0.5226% | -0.1967% | +0.1726% | 534 | 0 |
| plucky-hollow-walrus | 5,757 | 0.0254% | 0.0894% | 1.0584% | -0.0001% | +0.1304% | 2,846 | 0 |
| lucky-glacial-urchin | 5,757 | 0.0603% | 0.2809% | 0.5049% | -0.0598% | +0.1040% | 650 | 0 |
| wry-marbled-puffin | 5,757 | 0.3057% | 1.0248% | 1.3217% | -0.5070% | +0.0754% | 49 | 0 |
| lucky-crystalline-narwhal | 5,757 | 0.0329% | 1.2043% | 1.3702% | -0.0524% | +0.0670% | 195 | 0 |
| brisk-umbral-bison | 5,757 | 0.0304% | 0.3444% | 0.4752% | -0.0843% | +0.0171% | 3 | 0 |
| curious-lunar-otter | 5,757 | 0.0060% | 0.0134% | 0.0161% | -0.0090% | +0.0011% | 72 | 0 |
| sly-saffron-ocelot | 5,757 | 0.1350% | 0.3122% | 0.3988% | -0.4540% | +0.0000% | 4 | 0 |
| witty-tangerine-walrus | 5,757 | 0.0024% | 0.0107% | 0.0198% | -0.0075% | +0.0000% | 11 | 0 |
| bold-nebulous-dingo | 5,757 | 0.0877% | 0.2598% | 0.4614% | +0.0000% | +0.0000% | 5,757 | 0 |
| vivid-cobalt-marmot | 5,757 | 0.5044% | 0.7692% | 0.8238% | -0.7956% | -0.4762% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **286** opened: 46 closed by a swap, 54 by drift, 186 still open when the budget ran out. Median lifetime **213 blocks** (60.1 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 29 | 225 blocks | 97% | +1.0054% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 26 | 227 blocks | 92% | +0.5653% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 24 | 230 blocks | 100% | +0.9698% |
| curious-oblique-egret | Juniper→Opal Quay | 22 | 228 blocks | 82% | +0.7097% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 20 | 238 blocks | 85% | +0.8101% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 17 | 74 blocks | 24% | +0.1398% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 181 | 233 blocks | nothing pays | 0.5 ETH | -0.361155 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 159 | 234 blocks | nothing pays | 0.5 ETH | -0.326639 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 158 | 231 blocks | nothing pays | 0.5 ETH | -0.361596 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,813** reads across 18 cycles, 33,445 positive after fees; 606 quoted as a round trip, 0 cleared, best quoted net -0.000015 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Rowan Quay → Opal Row | 3,221 | 3,162 | +1.5067% |
| Lemur→Lemur→Zebra→Lemur | Opal Cross → Juniper → Opal Row | 2,960 | 1,877 | +1.4476% |
| Lemur→Zebra→WETH→Lemur | Opal Row → Rowan Quay → Rowan Quay | 2,536 | 2,462 | +1.4415% |
| Lemur→Zebra→Lemur→Lemur | Opal Row → Juniper → Opal Cross | 2,797 | 1,416 | +1.4087% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 3,197 | 3,194 | +1.0837% |

## The census

The wider net: 490 pools on the chain read from a public listing at 23:41 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| jolly-glacial-urchin | +4.8125% | $126,322 |
| candid-tidal-salmon | +4.6430% | $113,986 |
| cheeky-cosmic-tapir | +2.0055% | $95,588 |
| frisky-electric-gecko | +0.7316% | $54,890 |
| brisk-umbral-bison | +0.0552% | $179,506 |

## The frontier

Four scouts read public sources only (last run 23:05 ET):

- **Intents.** Across pays a filler +0.010% to +0.092% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.91% fixed against 7.23% variable (+4.67 pts, $2,874,176 deep); Aave Lemur supplies 3.06%, borrows 4.06%; best basis carry BTC: funding 1.37% − Lemur 3.06% = -1.69 pts.
- **TON.** 49 Heron pools above $50,000 on two DEXes (51,460 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.628% with a $44,824 thin leg. Heron ≈ $0.772.
- **Tokenised treasuries.** 4 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 8 pools from $0.99089 to $1.0064 (+1.57%), deepest on eth at $1.0064. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:02 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 73 ms | 60 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 60 ms | 63 ms | 0 | yes |
| public | 1rpc.io | 86 ms | 354 ms | 0 | yes |
| public | arbitrum.drpc.org | 56 ms | 55 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 11, 01:16 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
