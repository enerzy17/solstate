# Solana Ecosystem State Report

Generated **2026-12-10T10:28:43Z** in 16.9s across 17 HTTP calls.

> **Status:** 1 warning-level anomaly. Data completeness 92.9% (13/14 probes returned data). History depth: 76 prior runs.

## Anomalies

- [WARNING] **commission_zero_count** (statistical) - commission_zero_count is 4.4 robust deviations from its 76-point median of 219, a 5.9% move.

## Network performance

| Metric | Value |
| --- | --- |
| Health | ok |
| Epoch | 1,110 |
| Epoch progress | 56.94% |
| Epoch time remaining (est.) | 20h 39m |
| Absolute slot | 479,766,002 |
| Block height | 457,773,924 |
| TPS (all) | 1,215.15 |
| TPS (non-vote) | 1,215.15 |
| TPS (30-sample mean) | 1,277.33 |
| Slot time | 209.10 ms |
| Block lag vs wall clock | 0s |
| Lifetime transactions | 570,565,700,511 |

## Validators

| Metric | Value |
| --- | --- |
| Active | 636 |
| Delinquent | 39 |
| Delinquent share of stake | 0.05% |
| Total active stake | 413.71M SOL |
| Nakamoto coefficient | 18 |
| Stake in top 10 | 25.03% |
| Stake in top 20 | 35.67% |
| Stake in top 50 | 56.51% |
| Median commission | 5.00% |
| Validators at 0% commission | 206 |
| Validators at 100% commission | 64 |

### Largest validators by active stake

| # | Node | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `HEL1USMZKAL2...` | 16.33M | 3.95% | 0.00% |
| 2 | `Fd7btgySsrju...` | 16.20M | 3.92% | 7.00% |
| 3 | `DRpbCBMxVnDK...` | 11.48M | 2.77% | 0.00% |
| 4 | `7jtWrBuj9k2E...` | 10.20M | 2.46% | 10.00% |
| 5 | `E1r4Psq84tHf...` | 10.10M | 2.44% | 0.00% |
| 6 | `C8Bey3LKVJHV...` | 8.93M | 2.16% | 7.00% |
| 7 | `JUPiTERkf97e...` | 8.90M | 2.15% | 5.00% |
| 8 | `EvnRmnMrd69k...` | 7.95M | 1.92% | 7.00% |
| 9 | `Awes4Tr6TX8J...` | 7.01M | 1.69% | 0.00% |
| 10 | `5pPRHniefFjk...` | 6.44M | 1.56% | 5.00% |
| 11 | `5Cchr1XGEg7d...` | 6.10M | 1.47% | 10.00% |
| 12 | `9jxgosAfHgHz...` | 4.48M | 1.08% | 100.00% |
| 13 | `Fc6NNdS2j3Em...` | 4.43M | 1.07% | 5.00% |
| 14 | `9rkJMARqK6VB...` | 4.35M | 1.05% | 8.00% |
| 15 | `9eGrDohdNTAo...` | 4.30M | 1.04% | 5.00% |

### Largest delinquent validators

| Node | Stake (SOL) | Last vote |
| --- | --- | --- |
| `BRAZAtTTzR2E...` | 132.30K | 479,705,652 |
| `BULKzVM41WAy...` | 37.33K | 479,290,266 |
| `PAD9aPiKJGcb...` | 24.15K | 475,213,698 |
| `Mwz8VgAEnPtf...` | 11.50K | 479,039,127 |
| `ssx2rHZNVy6J...` | 5.19K | 475,199,999 |
| `GZ4U21pYmFkC...` | 3.04K | 473,903,999 |
| `nodeEgRVkbYL...` | 1.53K | 477,545,723 |
| `FsEq1UFSucxy...` | 1.52K | 478,655,999 |
| `4W3jdXyqhLCj...` | 663.70 | 476,055,053 |
| `2Df1aLCRYi3J...` | 537.51 | 478,653,331 |

## Economic indicators

| Metric | Value |
| --- | --- |
| SOL price | $59.72 |
| SOL 24h | -1.62% |
| SOL 7d | -8.23% |
| SOL 30d | -30.16% |
| Market cap | $35.47B |
| Spot volume 24h | $3.94B |
| Circulating supply | 593.92M SOL |
| Circulating share | 92.94% |
| DeFi TVL | $4.18B |
| TVL 24h | 0.89% |
| TVL 7d | -10.34% |
| Stablecoin supply | $13.15B |
| DEX volume 24h | $1.24B |
| DEX volume 7d | $11.54B |
| Chain fees 24h (REV proxy) | $6.19M |

_REV basis: DeFiLlama chain fees (24h). Proxy, not an official REV series._

## Upgrades and proposals

- **Alpenglow** - Consensus replacement (Votor + Rotor) targeting ~150ms finality, retiring the current TowerBFT vote-by-transaction design.
- **SIMD-0525** - Referenced in the brief as an upcoming change; tracked live from the solana-improvement-documents repository feed.
- **Firedancer** - Independent validator client from Jump; matters for client diversity and therefore for liveness risk.

SIMDs referenced in the last feed window: SIMD-0005, SIMD-0504, SIMD-0676, SIMD-0511, SIMD-0674, SIMD-0741, SIMD-0645, SIMD-0743, SIMD-0742, SIMD-0579, SIMD-0506, SIMD-0706

## Ecosystem news

- [Release v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0)
- [Release v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2)
- [SIMD-0676: On-Chain Epoch Stakes (#676)](https://github.com/solana-foundation/solana-improvement-documents/commit/1974773ff2279699b534e41934248c40a1413bfa)
- [rewards: Use live block commission collector (#700)](https://github.com/solana-foundation/solana-improvement-documents/commit/84d9b495da43121f6b140e7663e90006f0f15abb)
- [VoteStateV5: updates to break dependency on SIMD-0674 (#740)](https://github.com/solana-foundation/solana-improvement-documents/commit/9aff56d713f8599714ac091b660cd7c818872105)
- [SIMD-0741: Remove Transaction V0 (#741)](https://github.com/solana-foundation/solana-improvement-documents/commit/7ce5ed14a177a1473cb64e897404b98fd4081c4b)
- [SIMD-0645: SVM JIT intrinsics sol_multi3 (#645)](https://github.com/solana-foundation/solana-improvement-documents/commit/8ffed2dd3805c2e2f4809c499105bbdf93efbdcb)
- [SIMD-0743: Increase TxV1 Account Lock Limit to 128 (#743)](https://github.com/solana-foundation/solana-improvement-documents/commit/22864419d5cd57ba9bea0a004cc0aeda91cec489)
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes (#742)](https://github.com/solana-foundation/solana-improvement-documents/commit/40a236e2d6027d4ed2d9eadb44db47303671b708)
- [Release v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1)
- [Release v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2)
- [SIMD-0579: Keccak-p1600 syscall (#579)](https://github.com/solana-foundation/solana-improvement-documents/commit/7a56bc9241056930caa2312bf0c8790a6799bccf)
- [Release v4.5.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-beta.0)
- [Release v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0)
- [Withdraw SIMD-0506 (#738)](https://github.com/solana-foundation/solana-improvement-documents/commit/1536c3eceda1779de191453246f939e53d8d7c94)

## Not collected

Listing these explicitly is deliberate: a gap that is named is a gap a reader can reason about, and no number in this report is a guess standing in for one.

- **daily_active_addresses** - No key-free public endpoint. Available via Dune; enable with --dune-key.
- **tokenized_equity_volume** - Issuer-level breakdown (xStocks et al.) needs Dune or a vendor API.
- **mev_tips** - Jito tip data needs the Jito API; excluded to keep the run key-free.
- **ecosystem/https://solana.com/news/rss.xml** - probe failed: HTTP 429

---

Produced by solstate. Every figure above comes from a public endpoint that needs no API key. Source and freshness for each probe is in `report.json` under `collection.probes`.
