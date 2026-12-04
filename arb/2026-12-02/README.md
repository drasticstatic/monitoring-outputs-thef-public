<div align="center">

# Arbitrage observer — 2026-12-02

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--02-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.03 h observed, 5,733 polls, 4,818 candidates, 0 cleared costs, 0 would have fired; 265 chases; best -0.000007 ETH on plucky-hollow-walrus Juniper→Rowan Quay at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.03 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,733 · 97,460 |
| Pairs watched · pools priced | 17 · 83 |
| Study to date (observed) | **901.67 h** of 168 h (536.7%) |
| Study to date (calendar, to the last poll) | 919.25 h |
| Heartbeat | last poll Dec 2, 23:59 ET, block 529,661,642 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,818 | 4,818 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 06:49 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0363% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 04:27 ET | curious-umbral-gecko | Juniper→Rowan Quay | +0.0709% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 06:58 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0353% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 02:07 ET | curious-umbral-gecko | Juniper→Rowan Quay | +0.0713% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |
| 13:13 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0153% | 0.05 ETH | -0.000009 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | 5,733 | 0.0777% | 0.1956% | 1.1825% | +0.0575% | +0.6720% | 5,228 | 5 |
| sly-prismatic-newt | 5,733 | 0.1705% | 1.2137% | 1.8742% | -0.1821% | +0.6447% | 546 | 137 |
| steady-lunar-wombat | 5,733 | 0.1404% | 1.1299% | 1.4164% | -0.0105% | +0.3664% | 1,949 | 52 |
| curious-umbral-gecko | 5,733 | 0.0312% | 0.0606% | 1.0183% | +0.0107% | +0.3058% | 4,263 | 1 |
| nimble-woolly-zebra | 5,733 | 0.1040% | 0.2340% | 0.3450% | +0.0296% | +0.2748% | 4,026 | 0 |
| lucky-glacial-urchin | 5,733 | 0.0563% | 0.2444% | 0.3575% | -0.0625% | +0.0694% | 475 | 0 |
| witty-glacial-pangolin | 5,733 | 0.0402% | 0.3363% | 0.4122% | -0.0640% | +0.0622% | 195 | 0 |
| plucky-hollow-walrus | 5,733 | 0.0189% | 0.0773% | 0.1007% | -0.0036% | +0.0417% | 2,313 | 0 |
| lucky-crystalline-narwhal | 5,733 | 0.0207% | 1.1014% | 1.3194% | -0.0509% | +0.0379% | 61 | 0 |
| steady-electric-quokka | 5,733 | 0.1717% | 0.3119% | 0.3806% | -0.1783% | +0.0306% | 442 | 0 |
| bold-nebulous-dingo | 5,732 | 0.0540% | 0.1853% | 0.2061% | +0.0000% | +0.0000% | 5,732 | 0 |
| witty-tangerine-walrus | 5,733 | 0.0019% | 0.0099% | 0.0141% | -0.0084% | -0.0035% | 0 | 0 |
| curious-lunar-otter | 5,733 | 0.0038% | 0.0058% | 0.0103% | -0.0112% | -0.0047% | 0 | 0 |
| brisk-umbral-bison | 5,733 | 0.0208% | 0.3196% | 0.3702% | -0.0868% | -0.0292% | 0 | 0 |
| sly-saffron-ocelot | 5,733 | 0.1036% | 0.2128% | 0.3320% | -0.4792% | -0.2525% | 0 | 0 |
| wry-marbled-puffin | 5,733 | 0.2927% | 0.8643% | 0.9053% | -0.6021% | -0.3947% | 0 | 0 |
| vivid-cobalt-marmot | 5,733 | 0.4987% | 0.7405% | 0.7960% | -0.8013% | -0.5040% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **265** opened: 4 closed by a swap, 99 by drift, 162 still open when the budget ran out. Median lifetime **206 blocks** (60.1 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| nimble-woolly-zebra | Opal Cross→Juniper | 39 | 208 blocks | 56% | +0.2459% |
| nimble-woolly-zebra | Juniper→Opal Cross | 38 | 201 blocks | 55% | +0.2700% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 37 | 216 blocks | 78% | +0.3922% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 34 | 214 blocks | 79% | +0.2321% |
| curious-oblique-egret | Opal Quay→Juniper | 22 | 209 blocks | 82% | +0.1542% |
| curious-oblique-egret | Juniper→Opal Quay | 18 | 214 blocks | 72% | +0.2668% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 189 | 195 blocks | nothing pays | 0.5 ETH | -0.364164 ETH | — |
| curious-oblique-egret | Opal Quay→Juniper | 173 | 199 blocks | nothing pays | 0.5 ETH | -0.364183 ETH | — |
| nimble-woolly-zebra | Opal Cross→Juniper | 188 | 194 blocks | nothing pays | 0.5 ETH | -0.122817 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,597** reads across 18 cycles, 24,248 positive after fees; 762 quoted as a round trip, 0 cleared, best quoted net -0.000012 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Zebra→Egret→WETH | Opal Cross → Opal Hill → Juniper | 3,099 | 2,147 | +0.7797% |
| Egret→Lemur→Zebra→Egret | Juniper → Juniper → Opal Hill | 2,671 | 1,905 | +0.7747% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Rowan Cross | 3,062 | 1,951 | +0.6900% |
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Rowan Cross | 2,634 | 1,707 | +0.6530% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Opal Quay | 2,981 | 2,942 | +0.6336% |

## The census

The wider net: 497 pools on the chain read from a public listing at 23:53 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| jolly-glacial-urchin | +36.5793% | $260,726 |
| frisky-electric-gecko | +1.5178% | $76,555 |
| candid-tidal-salmon | +1.2139% | $229,820 |
| cheeky-cosmic-tapir | +0.4907% | $200,389 |
| focused-winsome-zebra | +0.0086% | $405,576 |

## The frontier

Four scouts read public sources only (last run 23:55 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.87% fixed against 6.84% variable (+3.02 pts, $3,230,316 deep); Aave Lemur supplies 4.07%, borrows 4.93%; best basis carry ETH: funding 1.37% − Lemur 4.07% = -2.71 pts.
- **TON.** 52 Heron pools above $50,000 on two DEXes (51,216 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.746% with a $53,557 thin leg. Heron ≈ $0.925.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 7 pools from $0.99197 to $1.01226 (+2.05%), deepest on eth at $0.99445. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:55 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 3.48 blocks/s (median block 302 ms); a 15 s poll spans about 50 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 55 ms | 66 ms | 1 | yes |
| public | arb1.arbitrum.io | 81 ms | 69 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 64 ms | 71 ms | 0 | yes |
| public | 1rpc.io | 1,578 ms | 1,630 ms | 2 | yes |
| public | arbitrum.drpc.org | 82 ms | 88 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 4, 00:04 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
