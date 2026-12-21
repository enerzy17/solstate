# Solana Ecosystem State Report

Generated **2026-12-21T05:50:37Z** in 16.0s across 17 HTTP calls.

> **Status:** No anomalies above threshold. Data completeness 92.9% (13/14 probes returned data). History depth: 70 prior runs.

## Anomalies

Nothing outside the configured thresholds or the statistical baseline.

## Network performance

| Metric | Value |
| --- | --- |
| Health | ok |
| Epoch | 1,120 |
| Epoch progress | 57.98% |
| Epoch time remaining (est.) | 20h 10m |
| Absolute slot | 484,090,485 |
| Block height | 462,092,043 |
| TPS (all) | 1,354.52 |
| TPS (non-vote) | 1,354.52 |
| TPS (30-sample mean) | 1,244.53 |
| Slot time | 214.30 ms |
| Block lag vs wall clock | 1s |
| Lifetime transactions | 572,124,433,691 |

## Validators

| Metric | Value |
| --- | --- |
| Active | 642 |
| Delinquent | 45 |
| Delinquent share of stake | 0.06% |
| Total active stake | 413.47M SOL |
| Nakamoto coefficient | 18 |
| Stake in top 10 | 25.20% |
| Stake in top 20 | 35.88% |
| Stake in top 50 | 56.38% |
| Median commission | 5.00% |
| Validators at 0% commission | 204 |
| Validators at 100% commission | 67 |

### Largest validators by active stake

| # | Node | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `AgasPtDaFpC1...` | 16.69M | 4.04% | 7.00% |
| 2 | `HEL1USMZKAL2...` | 16.29M | 3.94% | 0.00% |
| 3 | `DRpbCBMxVnDK...` | 11.08M | 2.68% | 0.00% |
| 4 | `7jtWrBuj9k2E...` | 10.43M | 2.52% | 10.00% |
| 5 | `E1r4Psq84tHf...` | 9.99M | 2.42% | 0.00% |
| 6 | `E8fRwe9kbkZL...` | 9.21M | 2.23% | 7.00% |
| 7 | `JUPiTERkf97e...` | 8.96M | 2.17% | 5.00% |
| 8 | `EvnRmnMrd69k...` | 8.07M | 1.95% | 7.00% |
| 9 | `Awes4Tr6TX8J...` | 6.94M | 1.68% | 0.00% |
| 10 | `5pPRHniefFjk...` | 6.55M | 1.59% | 5.00% |
| 11 | `5Cchr1XGEg7d...` | 6.23M | 1.51% | 10.00% |
| 12 | `Fc6NNdS2j3Em...` | 4.64M | 1.12% | 5.00% |
| 13 | `9jxgosAfHgHz...` | 4.48M | 1.08% | 100.00% |
| 14 | `9rkJMARqK6VB...` | 4.37M | 1.06% | 8.00% |
| 15 | `GnC339vkyXRm...` | 4.22M | 1.02% | 7.00% |

### Largest delinquent validators

| Node | Stake (SOL) | Last vote |
| --- | --- | --- |
| `EPFZFVrXuveE...` | 78.26K | 483,407,999 |
| `Fy7RCjDdFLG8...` | 69.34K | 483,839,999 |
| `SyndicAgdEph...` | 30.18K | 483,407,999 |
| `PAD9aPiKJGcb...` | 22.07K | 475,213,698 |
| `7pR7t5axFfkg...` | 12.56K | 481,068,629 |
| `6XJ4aKjsKQsT...` | 3.78K | 483,415,948 |
| `Mwz8VgAEnPtf...` | 3.27K | 479,039,127 |
| `GZ4U21pYmFkC...` | 2.18K | 473,903,999 |
| `7Nn8qBJey7vX...` | 1.90K | 480,383,999 |
| `nodeEgRVkbYL...` | 1.53K | 477,545,723 |

## Economic indicators

| Metric | Value |
| --- | --- |
| SOL price | $59.11 |
| SOL 24h | -0.18% |
| SOL 7d | 2.08% |
| SOL 30d | -10.41% |
| Market cap | $35.22B |
| Spot volume 24h | $1.90B |
| Circulating supply | 595.91M SOL |
| Circulating share | 93.17% |
| DeFi TVL | $4.02B |
| TVL 24h | -1.19% |
| TVL 7d | 0.23% |
| Stablecoin supply | $12.51B |
| DEX volume 24h | $884.52M |
| DEX volume 7d | $6.62B |
| Chain fees 24h (REV proxy) | $5.14M |

_REV basis: DeFiLlama chain fees (24h). Proxy, not an official REV series._

## Upgrades and proposals

- **Alpenglow** - Consensus replacement (Votor + Rotor) targeting ~150ms finality, retiring the current TowerBFT vote-by-transaction design.
- **SIMD-0525** - Referenced in the brief as an upcoming change; tracked live from the solana-improvement-documents repository feed.
- **Firedancer** - Independent validator client from Jump; matters for client diversity and therefore for liveness risk.

SIMDs referenced in the last feed window: SIMD-0005, SIMD-0504, SIMD-0676, SIMD-0759, SIMD-0701, SIMD-0511, SIMD-0674, SIMD-0741, SIMD-0645, SIMD-0743, SIMD-0742

## Ecosystem news

- [Amend SIMD-0676 to omit historical vote and root slots (#768)](https://github.com/solana-foundation/solana-improvement-documents/commit/4197d41dd8c1b208cdcedf227f5db884e097d567)
- [amend 558: support multiple leaders (#767)](https://github.com/solana-foundation/solana-improvement-documents/commit/a00e2e24029c81a2383fc142fb374971e25886be)
- [SIMD-0759: Typed Transaction Signers (#759)](https://github.com/solana-foundation/solana-improvement-documents/commit/74c50984158b8fd7271cd4af95e274aa9b0e96e7)
- [Release v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1)
- [Release v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0)
- [Amend SIMD-0701: remove epoch-keyed fields (#766)](https://github.com/solana-foundation/solana-improvement-documents/commit/57104715aeb8cccb499fe70890acb5722bf25614)
- [VoteStateV5: clarifications on when deserialization must fail (#746)](https://github.com/solana-foundation/solana-improvement-documents/commit/eff6ac985142f973b12d1e378d9e04ac52553abb)
- [Release v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2)
- [SIMD-0676: On-Chain Epoch Stakes (#676)](https://github.com/solana-foundation/solana-improvement-documents/commit/1974773ff2279699b534e41934248c40a1413bfa)
- [rewards: Use live block commission collector (#700)](https://github.com/solana-foundation/solana-improvement-documents/commit/84d9b495da43121f6b140e7663e90006f0f15abb)
- [VoteStateV5: updates to break dependency on SIMD-0674 (#740)](https://github.com/solana-foundation/solana-improvement-documents/commit/9aff56d713f8599714ac091b660cd7c818872105)
- [SIMD-0741: Remove Transaction V0 (#741)](https://github.com/solana-foundation/solana-improvement-documents/commit/7ce5ed14a177a1473cb64e897404b98fd4081c4b)
- [SIMD-0645: SVM JIT intrinsics sol_multi3 (#645)](https://github.com/solana-foundation/solana-improvement-documents/commit/8ffed2dd3805c2e2f4809c499105bbdf93efbdcb)
- [SIMD-0743: Increase TxV1 Account Lock Limit to 128 (#743)](https://github.com/solana-foundation/solana-improvement-documents/commit/22864419d5cd57ba9bea0a004cc0aeda91cec489)
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes (#742)](https://github.com/solana-foundation/solana-improvement-documents/commit/40a236e2d6027d4ed2d9eadb44db47303671b708)

## Not collected

Listing these explicitly is deliberate: a gap that is named is a gap a reader can reason about, and no number in this report is a guess standing in for one.

- **daily_active_addresses** - No key-free public endpoint. Available via Dune; enable with --dune-key.
- **tokenized_equity_volume** - Issuer-level breakdown (xStocks et al.) needs Dune or a vendor API.
- **mev_tips** - Jito tip data needs the Jito API; excluded to keep the run key-free.
- **ecosystem/https://solana.com/news/rss.xml** - probe failed: HTTP 429

---

Produced by solstate. Every figure above comes from a public endpoint that needs no API key. Source and freshness for each probe is in `report.json` under `collection.probes`.
