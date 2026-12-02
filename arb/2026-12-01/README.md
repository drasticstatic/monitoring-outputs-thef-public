<div align="center">

# Arbitrage observer — 2026-12-01

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--01-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.00 h observed, 5,730 polls, 4,869 candidates, 0 cleared costs, 0 would have fired; 271 chases; best -0.000006 ETH on plucky-hollow-walrus Rowan Quay→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.00 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.91 h |
| Polls · pair samples | 5,730 · 97,410 |
| Pairs watched · pools priced | 17 · 83 |
| Study to date (observed) | **877.63 h** of 168 h (522.4%) |
| Study to date (calendar, to the last poll) | 895.25 h |
| Heartbeat | last poll Dec 1, 23:59 ET, block 529,356,664 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,869 | 4,867 | 0 | **0** | 10 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 22:46 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0393% | 0.05 ETH | -0.000006 ETH (-$0.01) | no |
| 18:32 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0384% | 0.05 ETH | -0.000006 ETH (-$0.01) | no |
| 11:50 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0107% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 22:54 ET | curious-umbral-gecko | Rowan Quay→Opal Quay | +0.0378% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 03:31 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0362% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| sly-prismatic-newt | 5,730 | 0.1963% | 1.2892% | 1.5728% | -0.1694% | +0.5228% | 947 | 147 |
| steady-lunar-wombat | 5,730 | 0.1397% | 0.6983% | 1.3966% | -0.0711% | +0.3466% | 1,638 | 27 |
| nimble-woolly-zebra | 5,730 | 0.0984% | 0.2363% | 0.4501% | +0.0195% | +0.2930% | 3,515 | 0 |
| curious-oblique-egret | 5,730 | 0.0659% | 0.1692% | 1.2659% | +0.0451% | +0.2626% | 5,232 | 0 |
| curious-umbral-gecko | 5,730 | 0.0367% | 0.0700% | 1.0486% | +0.0161% | +0.2322% | 4,634 | 0 |
| steady-electric-quokka | 5,730 | 0.1384% | 0.3127% | 0.5194% | -0.2115% | +0.1694% | 629 | 0 |
| lucky-glacial-urchin | 5,730 | 0.0736% | 0.2962% | 0.4595% | -0.0626% | +0.0865% | 458 | 0 |
| witty-glacial-pangolin | 5,730 | 0.0404% | 0.3308% | 0.4113% | -0.0629% | +0.0613% | 230 | 0 |
| plucky-hollow-walrus | 5,730 | 0.0235% | 0.0823% | 0.3194% | -0.0006% | +0.0522% | 2,756 | 0 |
| lucky-crystalline-narwhal | 5,730 | 0.0280% | 1.1724% | 1.3391% | -0.0571% | +0.0471% | 60 | 0 |
| curious-lunar-otter | 5,730 | 0.0039% | 0.0073% | 0.0201% | -0.0116% | +0.0022% | 8 | 0 |
| bold-nebulous-dingo | 5,730 | 0.0452% | 0.1165% | 0.3126% | +0.0000% | +0.0000% | 5,730 | 0 |
| witty-tangerine-walrus | 5,730 | 0.0026% | 0.0118% | 0.0167% | -0.0071% | -0.0003% | 0 | 0 |
| brisk-umbral-bison | 5,730 | 0.0193% | 0.3076% | 0.4001% | -0.0885% | -0.0207% | 0 | 0 |
| wry-marbled-puffin | 5,730 | 0.3195% | 0.8769% | 1.1847% | -0.6615% | -0.1153% | 0 | 0 |
| sly-saffron-ocelot | 5,730 | 0.0470% | 0.1465% | 0.4069% | -0.5372% | -0.1789% | 0 | 0 |
| vivid-cobalt-marmot | 5,730 | 0.3580% | 0.7271% | 0.7749% | -0.9420% | -0.5251% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **271** opened: 9 closed by a swap, 133 by drift, 129 still open when the budget ran out. Median lifetime **188 blocks** (53.9 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| nimble-woolly-zebra | Opal Cross→Juniper | 37 | 132 blocks | 49% | +0.2063% |
| curious-oblique-egret | Opal Quay→Juniper | 28 | 200 blocks | 54% | +0.1900% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 27 | 203 blocks | 56% | +0.1736% |
| nimble-woolly-zebra | Juniper→Opal Cross | 25 | 199 blocks | 56% | +1.1901% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 23 | 198 blocks | 65% | +0.1544% |
| curious-oblique-egret | Juniper→Opal Quay | 16 | 196 blocks | 56% | +0.2071% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 170 | 197 blocks | nothing pays | 0.5 ETH | -0.344221 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 179 | 189 blocks | nothing pays | 0.5 ETH | -0.344288 ETH | — |
| nimble-woolly-zebra | Opal Cross→Juniper | 167 | 192 blocks | nothing pays | 0.5 ETH | -0.125737 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,750** reads across 18 cycles, 23,641 positive after fees; 784 quoted as a round trip, 0 cleared, best quoted net -0.000015 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Opal Quay | 3,515 | 2,371 | +0.7221% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Juniper | 3,652 | 2,240 | +0.5989% |
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Hill → Juniper | 2,235 | 1,229 | +0.5841% |
| Egret→Lemur→Zebra→Egret | Juniper → Juniper → Opal Hill | 2,098 | 1,305 | +0.5717% |
| WETH→Egret→Lemur→WETH | Juniper → Opal Cross → Rowan Cross | 3,030 | 2,530 | +0.3721% |

## The census

The wider net: 493 pools on the chain read from a public listing at 23:53 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| jolly-glacial-urchin | +26.8692% | $291,415 |
| cheeky-cosmic-tapir | +9.4066% | $202,465 |
| sly-lunar-tapir | +0.8029% | $1,266,029 |
| focused-winsome-zebra | +0.3495% | $399,304 |
| lucky-crystalline-narwhal | +0.0339% | $84,208 |

## The frontier

Four scouts read public sources only (last run 23:55 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.83% fixed against 6.81% variable (+3.02 pts, $3,167,271 deep); Aave Lemur supplies 6.23%, borrows 7.27%; best basis carry BTC: funding 1.37% − Lemur 6.23% = -4.86 pts.
- **TON.** 53 Heron pools above $50,000 on two DEXes (51,137 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +5.027% with a $56,924 thin leg. Heron ≈ $0.980.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.05804 to $1.08066 (+2.14%), deepest on eth at $1.08066. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:55 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 3.46 blocks/s (median block 303 ms); a 15 s poll spans about 50 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 53 ms | 57 ms | 0 | yes |
| public | arb1.arbitrum.io | 72 ms | 73 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 62 ms | 74 ms | 0 | yes |
| public | 1rpc.io | 132 ms | 356 ms | 2 | yes |
| public | arbitrum.drpc.org | 93 ms | 94 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 2, 00:03 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
