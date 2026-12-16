<div align="center">

# Arbitrage observer — 2026-12-13

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--13-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.40 h observed, 5,755 polls, 5,810 candidates, 1 cleared costs, 0 would have fired; 283 chases; best +0.000010 ETH on curious-umbral-gecko Opal Cross→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.40 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,755 · 97,835 |
| Pairs watched · pools priced | 17 · 81 |
| Study to date (observed) | **1,178.69 h** of 168 h (701.6%) |
| Study to date (calendar, to the last poll) | 1,183.25 h |
| Heartbeat | last poll Dec 13, 23:59 ET, block 533,140,667 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,810 | 5,810 | 1 | **0** | 0 | +0.000010 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 00:01 ET | curious-umbral-gecko | Opal Cross→Juniper | +0.0676% | 0.05 ETH | +0.000010 ETH ($0.01) | yes |
| 07:05 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0253% | 0.05 ETH | -0.000005 ETH (-$0.01) | no |
| 06:17 ET | steady-lunar-wombat | Opal Cross→Juniper | +0.1544% | 0.01 ETH | -0.000005 ETH (-$0.01) | no |
| 06:18 ET | steady-lunar-wombat | Opal Cross→Juniper | +0.1544% | 0.01 ETH | -0.000005 ETH (-$0.01) | no |
| 10:35 ET | lucky-glacial-urchin | Juniper→Rowan Cross | +0.1172% | 0.01 ETH | -0.000006 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| nimble-woolly-zebra | 5,755 | 0.1010% | 0.2292% | 1.7618% | +0.0223% | +1.6618% | 3,635 | 1 |
| steady-lunar-wombat | 5,755 | 0.3082% | 1.7405% | 2.2152% | +0.0222% | +1.1652% | 3,013 | 570 |
| curious-oblique-egret | 5,755 | 0.1977% | 0.5607% | 1.2084% | +0.1577% | +1.0307% | 5,718 | 1,511 |
| witty-glacial-pangolin | 5,755 | 0.3194% | 0.7330% | 1.1291% | -0.0167% | +0.7791% | 2,544 | 518 |
| sly-prismatic-newt | 5,755 | 0.1571% | 1.1997% | 1.7645% | -0.1971% | +0.7145% | 776 | 121 |
| curious-umbral-gecko | 5,755 | 0.0651% | 0.1604% | 0.2469% | +0.0436% | +0.2110% | 5,296 | 0 |
| steady-electric-quokka | 5,755 | 0.1108% | 0.2953% | 0.4847% | -0.2025% | +0.1347% | 600 | 0 |
| lucky-glacial-urchin | 5,755 | 0.0816% | 0.2444% | 0.4089% | -0.0496% | +0.1172% | 997 | 0 |
| lucky-crystalline-narwhal | 5,755 | 0.0271% | 1.1046% | 1.3471% | -0.0395% | +0.0680% | 264 | 0 |
| plucky-hollow-walrus | 5,755 | 0.0187% | 0.0709% | 0.3173% | -0.0042% | +0.0425% | 2,134 | 0 |
| brisk-umbral-bison | 5,755 | 0.0233% | 0.3131% | 0.4300% | -0.0874% | +0.0138% | 1 | 0 |
| bold-nebulous-dingo | 5,755 | 0.0960% | 0.2864% | 0.7114% | +0.0000% | +0.0000% | 5,755 | 0 |
| witty-tangerine-walrus | 5,755 | 0.0051% | 0.0081% | 0.0130% | -0.0063% | -0.0040% | 0 | 0 |
| curious-lunar-otter | 5,755 | 0.0007% | 0.0025% | 0.0058% | -0.0143% | -0.0121% | 0 | 0 |
| wry-marbled-puffin | 5,755 | 0.3266% | 0.9602% | 1.2804% | -0.4920% | -0.0196% | 0 | 0 |
| vivid-cobalt-marmot | 5,755 | 0.4007% | 0.7564% | 1.1551% | -0.8993% | -0.1449% | 0 | 0 |
| sly-saffron-ocelot | 5,755 | 0.0557% | 0.1651% | 0.2653% | -0.5160% | -0.3036% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **283** opened: 25 closed by a swap, 54 by drift, 204 still open when the budget ran out. Median lifetime **196 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 34 | 197 blocks | 100% | +0.6899% |
| curious-oblique-egret | Opal Quay→Juniper | 30 | 209 blocks | 97% | +0.7539% |
| curious-umbral-gecko | Opal Quay→Rowan Quay | 25 | 149 blocks | 44% | +0.1981% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 19 | 196 blocks | 58% | +0.1577% |
| curious-umbral-gecko | Rowan Quay→Juniper | 18 | 192 blocks | 72% | +0.2087% |
| curious-umbral-gecko | Juniper→Rowan Quay | 16 | 190 blocks | 56% | +0.2153% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 179 | 216 blocks | nothing pays | 0.5 ETH | -0.360756 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 172 | 217 blocks | nothing pays | 0.5 ETH | -0.361467 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 138 | 222 blocks | nothing pays | 0.5 ETH | -0.324617 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,795** reads across 18 cycles, 32,855 positive after fees; 536 quoted as a round trip, 0 cleared, best quoted net -0.000020 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Lemur→Egret→WETH | Opal Quay → Opal Cross → Opal Cross | 3,016 | 2,883 | +1.6068% |
| Egret→Zebra→Lemur→Egret | Opal Cross → Juniper → Opal Cross | 3,211 | 2,212 | +1.6068% |
| WETH→Lemur→Zebra→WETH | Juniper → Juniper → Opal Quay | 1,531 | 1,531 | +1.0556% |
| Lemur→Zebra→WETH→Lemur | Opal Cross → Opal Quay → Juniper | 1,917 | 1,743 | +1.0532% |
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Hill → Opal Cross | 3,646 | 3,405 | +0.9435% |

## The census

The wider net: 485 pools on the chain read from a public listing at 23:41 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| sly-lunar-tapir | +8.1304% | $398,513 |
| quiet-oblique-ocelot | +2.7936% | $446,410 |
| frisky-electric-gecko | +1.1938% | $53,273 |
| merry-electric-gecko | -0.0040% | $128,242 |
| witty-tangerine-walrus | -0.1170% | $96,594 |

## The frontier

Four scouts read public sources only (last run 23:05 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.57% fixed against 7.12% variable (+4.45 pts, $2,893,352 deep); Aave Lemur supplies 3.20%, borrows 4.17%; best basis carry SOL: funding 1.37% − Lemur 3.20% = -1.83 pts.
- **TON.** 49 Heron pools above $50,000 on two DEXes (51,587 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.662% with a $44,762 thin leg. Heron ≈ $0.772.
- **Tokenised treasuries.** 4 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.07727 to $1.09724 (+1.85%), deepest on eth at $1.07727. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:00 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 73 ms | 63 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 74 ms | 80 ms | 0 | yes |
| public | 1rpc.io | 239 ms | 919 ms | 0 | yes |
| public | arbitrum.drpc.org | 62 ms | 48 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 15, 01:08 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
