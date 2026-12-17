<div align="center">

# Arbitrage observer — 2026-12-15

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--15-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.53 h observed, 5,733 polls, 6,024 candidates, 0 cleared costs, 0 would have fired; 287 chases; best -0.000006 ETH on lucky-glacial-urchin Juniper→Rowan Cross at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.53 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.91 h |
| Polls · pair samples | 5,733 · 91,728 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,227.68 h** of 168 h (730.8%) |
| Study to date (calendar, to the last poll) | 1,231.25 h |
| Heartbeat | last poll Dec 15, 23:59 ET, block 533,746,297 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 6,024 | 6,024 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 08:04 ET | lucky-glacial-urchin | Juniper→Rowan Cross | +0.1121% | 0.01 ETH | -0.000006 ETH | no |
| 16:29 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0414% | 0.05 ETH | -0.000007 ETH | no |
| 15:09 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0414% | 0.05 ETH | -0.000007 ETH | no |
| 14:42 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0415% | 0.05 ETH | -0.000007 ETH | no |
| 05:48 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0398% | 0.05 ETH | -0.000007 ETH | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,733 | 0.8251% | 1.8868% | 2.4038% | -0.0269% | +1.3538% | 2,487 | 1,430 |
| curious-oblique-egret | 5,733 | 0.2218% | 0.5947% | 1.4672% | +0.1930% | +0.9223% | 5,647 | 1,637 |
| witty-glacial-pangolin | 5,733 | 0.3232% | 0.7349% | 1.0941% | -0.0096% | +0.7441% | 2,729 | 637 |
| sly-prismatic-newt | 5,733 | 0.5654% | 1.4072% | 1.9000% | -0.7346% | +0.6000% | 619 | 111 |
| nimble-woolly-zebra | 5,733 | 0.1062% | 0.2523% | 0.3848% | +0.0241% | +0.3098% | 3,680 | 1 |
| curious-umbral-gecko | 5,733 | 0.0774% | 0.1863% | 1.0255% | +0.0567% | +0.2499% | 5,363 | 0 |
| wry-marbled-puffin | 5,733 | 0.3914% | 0.9138% | 1.4994% | -0.5946% | +0.1994% | 25 | 0 |
| steady-electric-quokka | 5,733 | 0.1449% | 0.3595% | 0.5098% | -0.2047% | +0.1598% | 538 | 0 |
| lucky-glacial-urchin | 5,733 | 0.0792% | 0.2414% | 0.4448% | -0.0575% | +0.1121% | 791 | 0 |
| plucky-hollow-walrus | 5,733 | 0.0270% | 0.0924% | 1.0501% | +0.0010% | +0.0945% | 3,022 | 0 |
| lucky-crystalline-narwhal | 5,733 | 0.0270% | 1.1725% | 1.3416% | -0.0566% | +0.0540% | 46 | 0 |
| brisk-umbral-bison | 5,733 | 0.0276% | 0.0792% | 0.3449% | -0.0839% | +0.0209% | 5 | 0 |
| sly-saffron-ocelot | 5,733 | 0.0793% | 0.2277% | 0.5434% | -0.5221% | +0.0000% | 5 | 0 |
| witty-tangerine-walrus | 5,733 | 0.0025% | 0.0114% | 0.0163% | -0.0069% | +0.0000% | 0 | 0 |
| curious-lunar-otter | 5,733 | 0.0037% | 0.0045% | 0.0059% | -0.0113% | -0.0091% | 0 | 0 |
| vivid-cobalt-marmot | 5,733 | 0.3720% | 0.7204% | 0.8563% | -0.9280% | -0.4437% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **287** opened: 74 closed by a swap, 11 by drift, 202 still open when the budget ran out. Median lifetime **206 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 27 | 211 blocks | 93% | +0.6217% |
| curious-umbral-gecko | Rowan Quay→Juniper | 26 | 203 blocks | 58% | +0.2149% |
| curious-oblique-egret | Opal Quay→Juniper | 26 | 205 blocks | 89% | +0.7162% |
| curious-umbral-gecko | Juniper→Rowan Quay | 25 | 197 blocks | 68% | +0.2353% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 25 | 214 blocks | 92% | +1.2640% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 22 | 198 blocks | 59% | +0.2199% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 178 | 212 blocks | nothing pays | 0.5 ETH | -0.360016 ETH | — |
| curious-oblique-egret | Opal Quay→Juniper | 175 | 212 blocks | nothing pays | 0.5 ETH | -0.359078 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 140 | 214 blocks | nothing pays | 0.5 ETH | -0.319534 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,024** reads across 16 cycles, 27,235 positive after fees; 532 quoted as a round trip, 0 cleared, best quoted net -0.000019 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Zebra→Egret→WETH | Juniper → Opal Hill → Juniper | 2,820 | 1,411 | +0.9774% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Juniper | 3,325 | 855 | +0.9687% |
| Egret→Lemur→Zebra→Egret | Juniper → Juniper → Opal Hill | 2,428 | 726 | +0.9309% |
| WETH→Lemur→Zebra→WETH | Opal Cross → Juniper → Opal Quay | 2,332 | 2,332 | +0.9250% |
| WETH→Egret→Zebra→WETH | Opal Cross → Opal Hill → Juniper | 2,933 | 1,180 | +0.9232% |

## The census

The wider net: 484 pools on the chain read from a public listing at 23:53 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| quiet-oblique-ocelot | +0.9052% | $446,410 |
| focused-winsome-zebra | +0.2150% | $398,430 |
| witty-tangerine-walrus | +0.1643% | $762,716 |
| brisk-umbral-bison | +0.1119% | $165,143 |
| curious-umbral-gecko | +0.1099% | $126,122 |

## The frontier

Four scouts read public sources only (last run 23:17 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.87% fixed against 7.11% variable (+4.76 pts, $2,732,047 deep); Aave Lemur supplies 3.22%, borrows 4.18%; best basis carry BTC: funding 1.37% − Lemur 3.22% = -1.85 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,671 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.664% with a $41,132 thin leg. Heron ≈ $0.710.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.06253 to $1.07734 (+1.39%), deepest on eth at $1.07734. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:00 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 65 ms | 63 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 61 ms | 61 ms | 0 | yes |
| public | 1rpc.io | 71 ms | 321 ms | 2 | yes |
| public | arbitrum.drpc.org | 53 ms | 56 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 16, 01:02 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
