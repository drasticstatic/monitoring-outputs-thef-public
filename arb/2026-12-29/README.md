<div align="center">

# Arbitrage observer — 2026-12-29

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--29-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 19.54 h observed, 4,603 polls, 4,171 candidates, 0 cleared costs, 0 would have fired; 217 chases; best -0.000004 ETH on lucky-crystalline-narwhal Opal Cross→Opal Hill at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **19.54 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 4,603 · 73,648 |
| Pairs watched · pools priced | 16 · 85 |
| Study to date (observed) | **1,551.87 h** of 168 h (923.7%) |
| Study to date (calendar, to the last poll) | 1,567.25 h |
| Heartbeat | last poll Dec 29, 23:59 ET, block 537,951,262 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,171 | 4,171 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 05:44 ET | lucky-crystalline-narwhal | Opal Cross→Opal Hill | +0.1192% | 0.01 ETH | -0.000004 ETH (-$0.01) | no |
| 10:07 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0256% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 09:41 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0792% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 09:40 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0792% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 09:43 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0792% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 4,603 | 0.8013% | 1.5974% | 2.5397% | -0.0869% | +1.4897% | 1,889 | 648 |
| curious-oblique-egret | 4,603 | 0.2072% | 0.5174% | 1.0930% | +0.1827% | +0.8066% | 4,548 | 1,159 |
| nimble-woolly-zebra | 4,603 | 0.1257% | 0.2828% | 0.4245% | +0.0375% | +0.3495% | 3,465 | 1 |
| sly-prismatic-newt | 4,603 | 0.5514% | 1.2618% | 1.5959% | -0.7337% | +0.2959% | 288 | 0 |
| lucky-crystalline-narwhal | 4,603 | 0.0494% | 1.1479% | 1.3158% | -0.0322% | +0.1192% | 807 | 0 |
| curious-umbral-gecko | 4,603 | 30.6069% | 53.3945% | 54.0533% | +0.0101% | +0.1009% | 3,326 | 0 |
| witty-glacial-pangolin | 4,603 | 0.0400% | 0.3190% | 0.4442% | -0.0624% | +0.0942% | 188 | 0 |
| lucky-glacial-urchin | 4,603 | 0.0824% | 0.3559% | 0.4802% | -0.0565% | +0.0869% | 751 | 0 |
| steady-electric-quokka | 4,603 | 0.1677% | 0.3372% | 0.4426% | -0.1803% | +0.0841% | 553 | 0 |
| plucky-hollow-walrus | 4,603 | 0.0180% | 0.0666% | 0.3784% | -0.0045% | +0.0433% | 1,680 | 0 |
| sly-saffron-ocelot | 4,603 | 0.1035% | 0.2549% | 0.3113% | -0.4904% | +0.0000% | 18 | 0 |
| witty-tangerine-walrus | 4,603 | 0.0023% | 0.0091% | 0.0119% | -0.0067% | -0.0015% | 0 | 0 |
| curious-lunar-otter | 4,603 | 0.0020% | 0.0058% | 0.0081% | -0.0130% | -0.0069% | 0 | 0 |
| brisk-umbral-bison | 4,603 | 0.0289% | 0.0577% | 0.3391% | -0.0883% | -0.0293% | 0 | 0 |
| wry-marbled-puffin | 4,603 | 0.0924% | 0.9302% | 1.0519% | -0.4204% | -0.0642% | 0 | 0 |
| vivid-cobalt-marmot | 4,603 | 0.2853% | 0.6856% | 0.8714% | -1.0147% | -0.4286% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **217** opened: 44 closed by a swap, 17 by drift, 156 still open when the budget ran out. Median lifetime **208 blocks** (60.2 s), p90 60.5 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| steady-lunar-wombat | Opal Hill→Opal Cross | 30 | 208 blocks | 67% | +1.0416% |
| curious-oblique-egret | Opal Quay→Juniper | 27 | 213 blocks | 100% | +0.5460% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 27 | 213 blocks | 85% | +0.6039% |
| nimble-woolly-zebra | Opal Cross→Juniper | 19 | 207 blocks | 63% | +0.2832% |
| nimble-woolly-zebra | Juniper→Opal Cross | 15 | 210 blocks | 67% | +0.2651% |
| curious-oblique-egret | Juniper→Opal Quay | 15 | 218 blocks | 93% | +0.6794% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (116 runs this day; the last at 23:59 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 190 | 209 blocks | nothing pays | 0.5 ETH | -0.373036 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 178 | 208 blocks | nothing pays | 0.5 ETH | -0.372749 ETH | — |
| curious-oblique-egret | Juniper→Opal Quay | 163 | 212 blocks | nothing pays | 0.5 ETH | -0.083345 ETH | — |

## Triangles

Three-pair cycles priced each poll: **36,824** reads across 16 cycles, 16,545 positive after fees; 404 quoted as a round trip, 0 cleared, best quoted net -0.000016 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Opal Cross → Opal Hill → Opal Quay | 2,527 | 1,159 | +0.9038% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Rowan Quay → Rowan Cross | 3,135 | 850 | +0.8058% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 3,032 | 3,031 | +0.7758% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Cross | 3,064 | 2,960 | +0.7019% |
| WETH→Lemur→Zebra→WETH | Rowan Quay → Juniper → Opal Quay | 1,571 | 1,566 | +0.6626% |

## The census

The wider net: 481 pools on the chain read from a public listing at 23:50 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| cheeky-cosmic-tapir | +70.1572% | $92,786 |
| candid-tidal-salmon | +70.1572% | $105,616 |
| steady-peculiar-capybara | +30.4141% | $92,811 |
| frisky-nebulous-jackal | +9.2256% | $241,827 |
| jolly-glacial-urchin | +6.2208% | $119,085 |

## The frontier

Four scouts read public sources only (last run 23:14 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.84% fixed against 7.15% variable (+2.69 pts, $2,979,441 deep); Aave Lemur supplies 3.28%, borrows 4.22%; best basis carry BTC: funding 1.37% − Lemur 3.28% = -1.91 pts.
- **TON.** 47 Heron pools above $50,000 on two DEXes (52,066 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 0 apart after fees. Heron ≈ $0.666.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 6 pools from $0.99062 to $1.00269 (+1.22%), deepest on eth at $0.99764. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

No wire probe ran this day (it runs nightly at 23:55 ET).

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 31, 01:10 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
