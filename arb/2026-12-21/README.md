<div align="center">

# Arbitrage observer — 2026-12-21

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--21-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 21.29 h observed, 5,006 polls, 4,519 candidates, 0 cleared costs, 0 would have fired; 246 chases; best -0.000004 ETH on plucky-hollow-walrus Rowan Quay→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **21.29 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.99 h |
| Polls · pair samples | 5,006 · 80,096 |
| Pairs watched · pools priced | 16 · 86 |
| Study to date (observed) | **1,361.00 h** of 168 h (810.1%) |
| Study to date (calendar, to the last poll) | 1,375.25 h |
| Heartbeat | last poll Dec 21, 23:59 ET, block 535,569,411 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,519 | 4,487 | 0 | **0** | 160 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 23:36 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0422% | 0.05 ETH | -0.000004 ETH (-$0.01) | no |
| 03:15 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.1025% | 0.01 ETH | -0.000006 ETH | no |
| 03:16 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.1025% | 0.01 ETH | -0.000006 ETH | no |
| 05:31 ET | lucky-glacial-urchin | Opal Cross→Rowan Cross | +0.0165% | 0.01 ETH | -0.000008 ETH | no |
| 03:24 ET | curious-umbral-gecko | Rowan Quay→Juniper | +0.0904% | 0.01 ETH | -0.000008 ETH | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,006 | 0.3344% | 2.0305% | 2.4712% | -0.0348% | +1.4212% | 1,884 | 1,231 |
| curious-oblique-egret | 5,006 | 0.2439% | 0.6728% | 1.1045% | +0.2168% | +1.0445% | 4,907 | 1,796 |
| curious-umbral-gecko | 5,006 | 174.2610% | 306.3076% | 409.4972% | +0.0330% | +0.6487% | 4,403 | 2 |
| witty-glacial-pangolin | 5,006 | 0.0593% | 0.6253% | 0.9161% | -0.0465% | +0.5661% | 1,613 | 197 |
| sly-prismatic-newt | 5,006 | 0.7624% | 1.2238% | 1.7296% | -0.5376% | +0.4296% | 157 | 2 |
| plucky-hollow-walrus | 5,006 | 0.0236% | 1.1688% | 1.3060% | -0.0019% | +0.2960% | 2,236 | 0 |
| nimble-woolly-zebra | 5,006 | 0.0728% | 0.1974% | 0.3430% | -0.0047% | +0.2552% | 2,354 | 0 |
| steady-electric-quokka | 5,006 | 0.1734% | 0.4118% | 0.5470% | -0.1764% | +0.1970% | 834 | 0 |
| lucky-glacial-urchin | 5,006 | 0.0776% | 0.3522% | 0.4641% | -0.0522% | +0.1227% | 738 | 0 |
| lucky-crystalline-narwhal | 5,006 | 0.0245% | 1.1878% | 1.3307% | -0.0582% | +0.0610% | 30 | 0 |
| witty-tangerine-walrus | 5,006 | 0.0025% | 0.0094% | 0.0999% | -0.0064% | +0.0259% | 1 | 0 |
| curious-lunar-otter | 5,006 | 0.0068% | 0.0121% | 0.0169% | -0.0082% | +0.0019% | 144 | 0 |
| sly-saffron-ocelot | 5,006 | 0.0902% | 0.2534% | 0.4807% | -0.5082% | +0.0000% | 2 | 0 |
| brisk-umbral-bison | 5,006 | 0.0218% | 0.2576% | 1.1349% | -0.0881% | -0.0085% | 0 | 0 |
| wry-marbled-puffin | 5,006 | 0.2767% | 0.8422% | 0.9669% | -0.6354% | -0.3331% | 0 | 0 |
| vivid-cobalt-marmot | 5,006 | 0.6296% | 0.7393% | 0.8585% | -0.6704% | -0.4415% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **246** opened: 38 closed by a swap, 22 by drift, 186 still open when the budget ran out. Median lifetime **210 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 29 | 210 blocks | 97% | +0.7082% |
| steady-lunar-wombat | Opal Cross→Opal Hill | 27 | 212 blocks | 85% | +1.0343% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 23 | 218 blocks | 100% | +0.6925% |
| curious-umbral-gecko | Opal Quay→Rowan Quay | 20 | 142 blocks | 40% | +0.1339% |
| curious-umbral-gecko | Juniper→Rowan Quay | 19 | 213 blocks | 58% | +0.1581% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 17 | 210 blocks | 94% | +0.7357% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (126 runs this day; the last at 23:53 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 190 | 213 blocks | nothing pays | 0.5 ETH | -0.370814 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 182 | 211 blocks | nothing pays | 0.5 ETH | -0.370479 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 140 | 211 blocks | nothing pays | 0.5 ETH | -0.109058 ETH | — |

## Triangles

Three-pair cycles priced each poll: **40,048** reads across 16 cycles, 22,354 positive after fees; 391 quoted as a round trip, 0 cleared, best quoted net -0.000018 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Opal Cross | 3,113 | 3,113 | +1.1308% |
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Rowan Cross | 3,376 | 2,207 | +0.9825% |
| Lemur→Zebra→WETH→Lemur | Rowan Cross → Opal Quay → Juniper | 2,195 | 2,148 | +0.9665% |
| Lemur→WETH→Zebra→Lemur | Opal Cross → Opal Quay → Opal Cross | 2,811 | 2,680 | +0.9463% |
| WETH→Lemur→Zebra→WETH | Rowan Quay → Juniper → Opal Quay | 1,893 | 1,890 | +0.9128% |

## The census

The wider net: 487 pools on the chain read from a public listing at 23:55 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| cheeky-cosmic-tapir | +30.4546% | $122,020 |
| merry-electric-gecko | -0.0048% | $158,294 |
| curious-umbral-gecko | -0.0752% | $132,666 |
| curious-oblique-egret | -0.1355% | $259,666 |
| witty-tangerine-walrus | -0.2014% | $641,107 |

## The frontier

Four scouts read public sources only (last run 23:18 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 2–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.40% fixed against 7.47% variable (+3.94 pts, $2,763,830 deep); Aave Lemur supplies 2.94%, borrows 4.00%; best basis carry BTC: funding 1.37% − Lemur 2.94% = -1.57 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,841 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.638% with a $42,019 thin leg. Heron ≈ $0.723.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 5 pools from $0.99316 to $1.02387 (+3.09%), deepest on cardano at $0.99752. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:02 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 65 ms | 65 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 56 ms | 63 ms | 0 | yes |
| public | 1rpc.io | 120 ms | — ms | 11 | yes |
| public | arbitrum.drpc.org | 52 ms | 57 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 23, 00:57 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
