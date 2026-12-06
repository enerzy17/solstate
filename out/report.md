# Solana Ecosystem State Report

Generated **2026-12-06T03:18:15Z** in 17.7s across 17 HTTP calls.

> **Status:** 3 warning-level anomalies. Data completeness 92.9% (13/14 probes returned data). History depth: 82 prior runs.

## Anomalies

- [WARNING] **commission_zero_count** (statistical) - commission_zero_count is 3.7 robust deviations from its 82-point median of 220, a 5.0% move.
- [WARNING] **sol_volume_24h_usd** (statistical) - sol_volume_24h_usd is 4.8 robust deviations from its 82-point median of 2.625e+09, a 165.5% move.
- [WARNING] **tvl_usd** (statistical) - tvl_usd is 3.6 robust deviations from its 82-point median of 4.686e+09, a 15.5% move.

## Network performance

| Metric | Value |
| --- | --- |
| Health | ok |
| Epoch | 1,106 |
| Epoch progress | 54.38% |
| Epoch time remaining (est.) | 21h 53m |
| Absolute slot | 478,026,913 |
| Block height | 456,036,254 |
| TPS (all) | 1,639.70 |
| TPS (non-vote) | 1,639.70 |
| TPS (30-sample mean) | 1,706.63 |
| Slot time | 212.80 ms |
| Block lag vs wall clock | 1s |
| Lifetime transactions | 569,952,018,443 |

## Validators

| Metric | Value |
| --- | --- |
| Active | 638 |
| Delinquent | 36 |
| Delinquent share of stake | 0.06% |
| Total active stake | 416.12M SOL |
| Nakamoto coefficient | 18 |
| Stake in top 10 | 24.76% |
| Stake in top 20 | 35.93% |
| Stake in top 50 | 56.36% |
| Median commission | 5.00% |
| Validators at 0% commission | 209 |
| Validators at 100% commission | 63 |

### Largest validators by active stake

| # | Node | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `HEL1USMZKAL2...` | 16.35M | 3.93% | 0.00% |
| 2 | `Fd7btgySsrju...` | 16.11M | 3.87% | 7.00% |
| 3 | `DRpbCBMxVnDK...` | 11.31M | 2.72% | 0.00% |
| 4 | `E1r4Psq84tHf...` | 10.15M | 2.44% | 0.00% |
| 5 | `7jtWrBuj9k2E...` | 10.00M | 2.40% | 10.00% |
| 6 | `C8Bey3LKVJHV...` | 9.02M | 2.17% | 7.00% |
| 7 | `JUPiTERkf97e...` | 8.86M | 2.13% | 5.00% |
| 8 | `EvnRmnMrd69k...` | 7.92M | 1.90% | 7.00% |
| 9 | `Awes4Tr6TX8J...` | 6.93M | 1.67% | 0.00% |
| 10 | `5pPRHniefFjk...` | 6.37M | 1.53% | 5.00% |
| 11 | `9eGrDohdNTAo...` | 6.36M | 1.53% | 5.00% |
| 12 | `5Cchr1XGEg7d...` | 6.01M | 1.44% | 10.00% |
| 13 | `9rkJMARqK6VB...` | 4.72M | 1.13% | 8.00% |
| 14 | `9jxgosAfHgHz...` | 4.48M | 1.08% | 100.00% |
| 15 | `Fc6NNdS2j3Em...` | 4.44M | 1.07% | 5.00% |

### Largest delinquent validators

| Node | Stake (SOL) | Last vote |
| --- | --- | --- |
| `FGiEdzde7Fco...` | 129.23K | 476,394,437 |
| `nodeEgRVkbYL...` | 82.89K | 477,545,723 |
| `PAD9aPiKJGcb...` | 24.37K | 475,213,698 |
| `ssx2rHZNVy6J...` | 5.25K | 475,199,999 |
| `GZ4U21pYmFkC...` | 3.09K | 473,903,999 |
| `4W3jdXyqhLCj...` | 664.72 | 476,055,053 |
| `CVgwMrWo9chK...` | 489.77 | 477,001,832 |
| `DBzsY3TC3PKr...` | 455.19 | 476,927,999 |
| `EimgziyPcdpP...` | 305.37 | 475,793,801 |
| `MicoB9cA9R6j...` | 238.19 | 475,735,457 |

## Economic indicators

| Metric | Value |
| --- | --- |
| SOL price | $59.14 |
| SOL 24h | 4.81% |
| SOL 7d | -16.04% |
| SOL 30d | -34.46% |
| Market cap | $35.07B |
| Spot volume 24h | $6.97B |
| Circulating supply | 593.06M SOL |
| Circulating share | 92.84% |
| DeFi TVL | $3.96B |
| TVL 24h | -0.20% |
| TVL 7d | -12.91% |
| Stablecoin supply | $11.86B |
| DEX volume 24h | $2.26B |
| DEX volume 7d | $10.65B |
| Chain fees 24h (REV proxy) | $7.07M |

_REV basis: DeFiLlama chain fees (24h). Proxy, not an official REV series._

## Upgrades and proposals

- **Alpenglow** - Consensus replacement (Votor + Rotor) targeting ~150ms finality, retiring the current TowerBFT vote-by-transaction design.
- **SIMD-0525** - Referenced in the brief as an upcoming change; tracked live from the solana-improvement-documents repository feed.
- **Firedancer** - Independent validator client from Jump; matters for client diversity and therefore for liveness risk.

SIMDs referenced in the last feed window: SIMD-0005, SIMD-0504, SIMD-0676, SIMD-0511, SIMD-0674, SIMD-0741, SIMD-0645, SIMD-0743, SIMD-0742, SIMD-0579, SIMD-0506, SIMD-0706

## Ecosystem news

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
- [100M CUs Pt2 (#698)](https://github.com/solana-foundation/solana-improvement-documents/commit/e4d2b0e1c035385a65a96b3875e5b92af5df868e)
- [SIMD-0706: Reject unknown syscalls and `sol_alloc_free_` (#706)](https://github.com/solana-foundation/solana-improvement-documents/commit/44a4406237de1597ce56c1d106161dda950cbc68)

## Not collected

Listing these explicitly is deliberate: a gap that is named is a gap a reader can reason about, and no number in this report is a guess standing in for one.

- **daily_active_addresses** - No key-free public endpoint. Available via Dune; enable with --dune-key.
- **tokenized_equity_volume** - Issuer-level breakdown (xStocks et al.) needs Dune or a vendor API.
- **mev_tips** - Jito tip data needs the Jito API; excluded to keep the run key-free.
- **ecosystem/https://solana.com/news/rss.xml** - probe failed: HTTP 429

---

Produced by solstate. Every figure above comes from a public endpoint that needs no API key. Source and freshness for each probe is in `report.json` under `collection.probes`.
