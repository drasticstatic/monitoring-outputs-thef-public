<div align="center">

# Arbitrage observer — 2026-12-31

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--31-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.40 h observed, 5,740 polls, 5,685 candidates, 0 cleared costs, 0 would have fired; 280 chases; best -0.000007 ETH on plucky-hollow-walrus Rowan Quay→Rowan Cross at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.40 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.92 h |
| Polls · pair samples | 5,740 · 91,840 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,600.66 h** of 168 h (952.8%) |
| Study to date (calendar, to the last poll) | 1,615.25 h |
| Heartbeat | last poll Dec 31, 23:59 ET, block 538,560,023 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,685 | 5,612 | 0 | **0** | 365 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 13:42 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0251% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 03:45 ET | curious-umbral-gecko | Juniper→Opal Quay | +0.0869% | 0.01 ETH | -0.000007 ETH (-$0.01) | no |
| 10:19 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0603% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 05:56 ET | lucky-glacial-urchin | Juniper→Opal Cross | +0.0419% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 05:55 ET | lucky-glacial-urchin | Juniper→Opal Cross | +0.0419% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,740 | 0.6410% | 1.6181% | 2.1138% | -0.0205% | +1.0638% | 2,514 | 786 |
| curious-oblique-egret | 5,740 | 0.1856% | 0.5468% | 1.0537% | +0.1539% | +1.0242% | 5,710 | 1,418 |
| nimble-woolly-zebra | 5,740 | 0.1484% | 0.2749% | 0.4363% | +0.0702% | +0.3615% | 4,622 | 6 |
| lucky-crystalline-narwhal | 5,740 | 0.0505% | 1.0819% | 1.3282% | -0.0282% | +0.2593% | 1,345 | 0 |
| sly-prismatic-newt | 5,740 | 0.6937% | 1.2959% | 1.5200% | -0.6063% | +0.2200% | 284 | 0 |
| steady-electric-quokka | 5,740 | 0.1331% | 0.2995% | 0.4990% | -0.2163% | +0.1490% | 525 | 0 |
| curious-umbral-gecko | 5,740 | 81.2682% | 242.0510% | 267.2067% | +0.0128% | +0.1241% | 4,463 | 0 |
| witty-glacial-pangolin | 5,740 | 0.0409% | 0.3042% | 0.4471% | -0.0607% | +0.0971% | 248 | 0 |
| lucky-glacial-urchin | 5,740 | 0.0643% | 0.3406% | 0.4477% | -0.0574% | +0.0825% | 699 | 0 |
| plucky-hollow-walrus | 5,740 | 0.0261% | 0.0694% | 0.3716% | +0.0021% | +0.0603% | 3,187 | 0 |
| curious-lunar-otter | 5,740 | 0.0061% | 0.0165% | 0.0431% | -0.0089% | +0.0140% | 323 | 0 |
| witty-tangerine-walrus | 5,740 | 0.0022% | 0.0122% | 0.0509% | -0.0065% | +0.0001% | 1 | 0 |
| sly-saffron-ocelot | 5,740 | 0.1351% | 0.3054% | 0.4414% | -0.4741% | +0.0000% | 22 | 0 |
| brisk-umbral-bison | 5,740 | 0.0289% | 0.0582% | 0.3454% | -0.0898% | -0.0120% | 0 | 0 |
| wry-marbled-puffin | 5,740 | 0.2839% | 0.8831% | 1.1271% | -0.5439% | -0.1729% | 0 | 0 |
| vivid-cobalt-marmot | 5,740 | 0.3949% | 0.7742% | 0.8501% | -0.9051% | -0.4499% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **280** opened: 36 closed by a swap, 13 by drift, 231 still open when the budget ran out. Median lifetime **210 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| steady-lunar-wombat | Opal Hill→Opal Cross | 34 | 217 blocks | 85% | +0.9444% |
| nimble-woolly-zebra | Juniper→Opal Cross | 28 | 211 blocks | 86% | +0.2586% |
| curious-oblique-egret | Opal Quay→Juniper | 27 | 215 blocks | 93% | +0.9038% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 20 | 213 blocks | 95% | +0.8920% |
| curious-oblique-egret | Juniper→Opal Quay | 20 | 210 blocks | 100% | +0.7099% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 19 | 212 blocks | 100% | +0.6359% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:59 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 189 | 209 blocks | nothing pays | 0.5 ETH | -0.373738 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 173 | 209 blocks | nothing pays | 0.5 ETH | -0.374469 ETH | — |
| curious-oblique-egret | Juniper→Opal Quay | 153 | 210 blocks | nothing pays | 0.5 ETH | -0.078776 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,072** reads across 16 cycles, 23,129 positive after fees; 499 quoted as a round trip, 0 cleared, best quoted net -0.000007 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Rowan Quay | 3,312 | 3,312 | +1.0073% |
| Lemur→WETH→Zebra→Lemur | Juniper → Opal Quay → Opal Cross | 3,061 | 2,957 | +0.9921% |
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Opal Quay | 3,646 | 1,821 | +0.9722% |
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Row → Juniper | 2,113 | 841 | +0.8661% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Opal Cross | 3,681 | 1,659 | +0.7422% |

## The census

The wider net: 480 pools on the chain read from a public listing at 23:50 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| candid-tidal-salmon | +66.5616% | $115,653 |
| cheeky-cosmic-tapir | +59.2642% | $103,326 |
| sly-glacial-jackal | +2.7417% | $182,155 |
| frisky-nebulous-jackal | +1.4854% | $295,406 |
| frisky-electric-gecko | +0.2592% | $51,975 |

## The frontier

Four scouts read public sources only (last run 23:55 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.59% fixed against 6.74% variable (+2.85 pts, $2,984,376 deep); Aave Lemur supplies 3.54%, borrows 4.39%; best basis carry BTC: funding 1.37% − Lemur 3.54% = -2.17 pts.
- **TON.** 47 Heron pools above $50,000 on two DEXes (52,103 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 1 apart after fees — best vivid-cobalt-tapir +5.527% with a $42,700 thin leg. Heron ≈ $0.692.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Manatee: 6 pools from $1.15524 to $1.16168 (+0.56%), deepest on near at $1.15576. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:55 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 3.48 blocks/s (median block 302 ms); a 15 s poll spans about 50 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 68 ms | 65 ms | 0 | yes |
| public | arb1.arbitrum.io | 76 ms | 92 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 77 ms | 79 ms | 0 | yes |
| public | 1rpc.io | 69 ms | 373 ms | 4 | yes |
| public | arbitrum.drpc.org | 74 ms | 76 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Jan 1, 00:03 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
