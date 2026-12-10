<div align="center">

# Arbitrage observer — 2026-12-07

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--07-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.00 h observed, 5,753 polls, 6,568 candidates, 1 cleared costs, 0 would have fired; 287 chases; best +0.000010 ETH on plucky-hollow-walrus Rowan Quay→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.00 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.99 h |
| Polls · pair samples | 5,753 · 97,800 |
| Pairs watched · pools priced | 17 · 81 |
| Study to date (observed) | **1,031.85 h** of 168 h (614.2%) |
| Study to date (calendar, to the last poll) | 1,039.25 h |
| Heartbeat | last poll Dec 7, 23:59 ET, block 531,321,251 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 6,568 | 6,538 | 1 | **0** | 151 | +0.000010 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 10:11 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0015% | 0.05 ETH | +0.000010 ETH ($0.02) | yes |
| 00:07 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0460% | 0.05 ETH | -0.000005 ETH (-$0.01) | no |
| 02:43 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0434% | 0.05 ETH | -0.000006 ETH (-$0.01) | no |
| 11:59 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0355% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 22:00 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.0924% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,753 | 1.3473% | 2.1944% | 2.5157% | +0.2973% | +1.4657% | 4,187 | 2,801 |
| witty-glacial-pangolin | 5,753 | 0.1440% | 1.0786% | 1.6721% | +0.0181% | +1.3221% | 3,292 | 1,465 |
| curious-oblique-egret | 5,753 | 0.2542% | 0.5803% | 1.2753% | +0.2253% | +0.9508% | 5,722 | 1,999 |
| sly-prismatic-newt | 5,753 | 0.1738% | 1.1988% | 1.6992% | -0.1816% | +0.6492% | 556 | 73 |
| curious-umbral-gecko | 5,753 | 0.0615% | 0.1406% | 1.0712% | +0.0403% | +0.4229% | 5,221 | 1 |
| nimble-woolly-zebra | 5,753 | 0.1026% | 0.2320% | 0.4232% | +0.0205% | +0.2701% | 3,743 | 0 |
| sly-saffron-ocelot | 5,753 | 0.1940% | 0.3960% | 0.8677% | -0.4033% | +0.2681% | 50 | 0 |
| plucky-hollow-walrus | 5,753 | 0.0253% | 0.0853% | 1.2263% | -0.0003% | +0.2173% | 2,822 | 0 |
| steady-electric-quokka | 5,753 | 0.1110% | 0.2966% | 0.5578% | -0.1664% | +0.2078% | 990 | 0 |
| wry-marbled-puffin | 5,753 | 0.4797% | 1.0178% | 1.4156% | -0.5653% | +0.1156% | 16 | 0 |
| lucky-glacial-urchin | 5,753 | 0.0587% | 0.3331% | 0.5069% | -0.0573% | +0.0924% | 576 | 0 |
| brisk-umbral-bison | 5,753 | 0.0328% | 0.3607% | 0.4674% | -0.0836% | +0.0434% | 11 | 0 |
| lucky-crystalline-narwhal | 5,753 | 0.0255% | 1.1465% | 1.3344% | -0.0566% | +0.0356% | 40 | 0 |
| curious-lunar-otter | 5,753 | 0.0033% | 0.0074% | 0.0171% | -0.0117% | +0.0021% | 140 | 0 |
| witty-tangerine-walrus | 5,753 | 0.0020% | 0.0090% | 0.0179% | -0.0096% | +0.0000% | 20 | 0 |
| bold-nebulous-dingo | 5,752 | 0.0887% | 0.2617% | 0.4602% | +0.0000% | +0.0000% | 5,752 | 0 |
| vivid-cobalt-marmot | 5,753 | 0.4978% | 0.7860% | 0.9435% | -0.8022% | -0.3565% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **287** opened: 3 closed by a swap, 98 by drift, 186 still open when the budget ran out. Median lifetime **219 blocks** (60.1 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| steady-lunar-wombat | Opal Hill→Opal Cross | 40 | 233 blocks | 98% | +1.4657% |
| curious-oblique-egret | Opal Quay→Juniper | 30 | 231 blocks | 90% | +0.6963% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 26 | 227 blocks | 96% | +0.7436% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 23 | 215 blocks | 70% | +0.6343% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 22 | 95 blocks | 18% | +0.4229% |
| curious-umbral-gecko | Rowan Quay→Juniper | 19 | 135 blocks | 32% | +0.1538% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 175 | 229 blocks | nothing pays | 0.5 ETH | -0.360149 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 175 | 227 blocks | nothing pays | 0.5 ETH | -0.361110 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 138 | 234 blocks | nothing pays | 0.5 ETH | -0.323144 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,777** reads across 18 cycles, 33,302 positive after fees; 602 quoted as a round trip, 0 cleared, best quoted net -0.000017 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| Lemur→Zebra→WETH→Lemur | Opal Row → Rowan Quay → Juniper | 3,166 | 3,125 | +1.3584% |
| Lemur→Zebra→Lemur→Lemur | Opal Row → Juniper → Rowan Cross | 3,856 | 2,435 | +1.3255% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Juniper → Opal Row | 2,587 | 2,550 | +0.9970% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 3,410 | 3,410 | +0.9536% |
| Lemur→Lemur→Zebra→Lemur | Opal Cross → Juniper → Opal Row | 1,897 | 904 | +0.9353% |

## The census

The wider net: 490 pools on the chain read from a public listing at 23:41 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| jolly-glacial-urchin | +10.1081% | $151,172 |
| frisky-nebulous-jackal | +6.2575% | $348,439 |
| quiet-oblique-ocelot | +4.3666% | $634,429 |
| sly-lunar-tapir | +3.5077% | $566,348 |
| candid-tidal-salmon | +2.3108% | $143,335 |

## The frontier

Four scouts read public sources only (last run 23:56 ET):

- **Intents.** Across pays a filler +0.010% to +0.092% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.94% fixed against 7.30% variable (+4.63 pts, $2,870,031 deep); Aave Lemur supplies 3.35%, borrows 4.25%; best basis carry BTC: funding 1.37% − Lemur 3.35% = -1.98 pts.
- **TON.** 51 Heron pools above $50,000 on two DEXes (51,399 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.278% with a $45,918 thin leg. Heron ≈ $0.789.
- **Tokenised treasuries.** 4 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.06636 to $1.07953 (+1.24%), deepest on eth at $1.07953. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:56 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 3.3 blocks/s (median block 303 ms); a 15 s poll spans about 50 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 70 ms | 47 ms | 0 | yes |
| public | arb1.arbitrum.io | 64 ms | 64 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 63 ms | 60 ms | 0 | yes |
| public | 1rpc.io | 167 ms | 2,469 ms | 4 | yes |
| public | arbitrum.drpc.org | 59 ms | 55 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 9, 01:11 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
