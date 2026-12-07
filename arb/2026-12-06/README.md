<div align="center">

# Arbitrage observer — 2026-12-06

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--06-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 28.95 h observed, 5,736 polls, 6,349 candidates, 0 cleared costs, 0 would have fired; 288 chases; best -0.000005 ETH on plucky-hollow-walrus Rowan Quay→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **28.95 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.92 h |
| Polls · pair samples | 5,736 · 97,373 |
| Pairs watched · pools priced | 17 · 81 |
| Study to date (observed) | **1,007.85 h** of 168 h (599.9%) |
| Study to date (calendar, to the last poll) | 1,015.25 h |
| Heartbeat | last poll Dec 6, 23:59 ET, block 531,001,019 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 6,349 | 6,318 | 0 | **0** | 165 | — | 0.00001207 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 18:55 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0475% | 0.05 ETH | -0.000005 ETH (-$0.01) | no |
| 10:22 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0443% | 0.05 ETH | -0.000005 ETH (-$0.01) | no |
| 08:00 ET | witty-glacial-pangolin | Opal Row→Opal Cross | +0.0272% | 0.01 ETH | -0.000006 ETH (-$0.01) | no |
| 12:06 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0061% | 0.05 ETH | -0.000006 ETH (-$0.01) | no |
| 13:52 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0422% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| witty-glacial-pangolin | 5,736 | 0.0787% | 0.5132% | 2.0185% | -0.0276% | +1.6685% | 1,868 | 263 |
| steady-lunar-wombat | 5,736 | 0.2990% | 1.6442% | 2.5411% | +0.0000% | +1.4911% | 2,877 | 826 |
| curious-oblique-egret | 5,736 | 0.2565% | 0.5637% | 1.3532% | +0.2228% | +0.9518% | 5,730 | 2,063 |
| sly-prismatic-newt | 5,735 | 0.2194% | 1.3424% | 1.7760% | -0.1503% | +0.7260% | 1,137 | 270 |
| plucky-hollow-walrus | 5,736 | 0.0327% | 1.0805% | 1.3245% | +0.0014% | +0.3145% | 3,093 | 15 |
| nimble-woolly-zebra | 5,736 | 0.1129% | 0.2497% | 0.3957% | +0.0296% | +0.2957% | 3,699 | 0 |
| curious-umbral-gecko | 5,736 | 0.0643% | 0.1378% | 1.1353% | +0.0422% | +0.2259% | 5,328 | 0 |
| wry-marbled-puffin | 5,735 | 0.3903% | 1.0423% | 1.4800% | -0.6236% | +0.1800% | 13 | 0 |
| lucky-glacial-urchin | 5,736 | 0.0573% | 0.3440% | 0.4760% | -0.0616% | +0.1092% | 707 | 0 |
| lucky-crystalline-narwhal | 5,736 | 0.0387% | 1.2028% | 1.3951% | -0.0546% | +0.0935% | 119 | 0 |
| steady-electric-quokka | 5,730 | 0.1455% | 0.3587% | 0.4286% | -0.1707% | +0.0786% | 898 | 0 |
| sly-saffron-ocelot | 5,736 | 0.2316% | 0.6361% | 0.8095% | -0.4478% | +0.0641% | 4 | 0 |
| witty-tangerine-walrus | 5,735 | 0.0016% | 0.0096% | 0.0710% | -0.0090% | +0.0585% | 101 | 0 |
| curious-lunar-otter | 5,736 | 0.0060% | 0.0255% | 0.0903% | -0.0109% | +0.0310% | 136 | 0 |
| brisk-umbral-bison | 5,735 | 0.0338% | 0.3579% | 0.4650% | -0.0851% | +0.0245% | 13 | 0 |
| bold-nebulous-dingo | 5,611 | 0.1244% | 0.2283% | 0.3631% | +0.0000% | +0.0000% | 5,611 | 0 |
| vivid-cobalt-marmot | 5,732 | 0.4630% | 0.7889% | 0.8899% | -0.8370% | -0.4101% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **288** opened: 9 closed by a swap, 113 by drift, 166 still open when the budget ran out. Median lifetime **218 blocks** (60.1 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| nimble-woolly-zebra | Opal Cross→Juniper | 27 | 131 blocks | 30% | +0.2318% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 26 | 233 blocks | 92% | +0.6650% |
| curious-oblique-egret | Juniper→Opal Quay | 21 | 230 blocks | 95% | +0.8247% |
| curious-umbral-gecko | Rowan Quay→Juniper | 20 | 95 blocks | 15% | +0.1347% |
| curious-oblique-egret | Opal Quay→Juniper | 19 | 237 blocks | 95% | +0.6688% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 18 | 233 blocks | 94% | +0.5398% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 174 | 223 blocks | nothing pays | 0.5 ETH | -0.361357 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 175 | 223 blocks | nothing pays | 0.5 ETH | -0.364055 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 149 | 222 blocks | nothing pays | 0.5 ETH | -0.122440 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,795** reads across 18 cycles, 33,036 positive after fees; 769 quoted as a round trip, 0 cleared, best quoted net -0.000015 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Rowan Quay → Opal Row | 3,354 | 3,316 | +1.7421% |
| Lemur→Lemur→Zebra→Lemur | Opal Cross → Juniper → Opal Row | 2,597 | 970 | +1.6615% |
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Hill → Juniper | 2,678 | 2,566 | +0.9308% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Rowan Quay | 3,261 | 3,261 | +0.8911% |
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Rowan Quay | 3,077 | 2,883 | +0.8712% |

## The census

The wider net: 490 pools on the chain read from a public listing at 23:42 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| jolly-glacial-urchin | +10.3688% | $186,090 |
| candid-tidal-salmon | +1.8330% | $169,408 |
| cheeky-cosmic-tapir | +0.3369% | $144,310 |
| curious-umbral-gecko | +0.2009% | $2,287,565 |
| plucky-hollow-walrus | +0.1040% | $555,427 |

## The frontier

Four scouts read public sources only (last run 23:55 ET):

- **Intents.** Across pays a filler +0.010% to +0.092% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.99% fixed against 7.11% variable (+4.88 pts, $2,515,748 deep); Aave Lemur supplies 3.12%, borrows 4.13%; best basis carry BTC: funding 1.37% − Lemur 3.12% = -1.75 pts.
- **TON.** 50 Heron pools above $50,000 on two DEXes (51,367 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.278% with a $46,899 thin leg. Heron ≈ $0.807.
- **Tokenised treasuries.** 4 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 6 pools from $0.98225 to $0.99917 (+1.72%), deepest on eth at $0.98225. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:55 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 3.15 blocks/s (median block 302 ms); a 15 s poll spans about 50 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 54 ms | 47 ms | 0 | yes |
| public | arb1.arbitrum.io | 72 ms | 70 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 68 ms | 60 ms | 0 | yes |
| public | 1rpc.io | 123 ms | 4,295 ms | 8 | yes |
| public | arbitrum.drpc.org | 72 ms | 88 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 7, 00:04 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
