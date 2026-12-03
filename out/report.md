# Solana Ecosystem State Report

Generated **2026-12-03T07:41:07Z** in 16.5s across 17 HTTP calls.

> **Status:** No anomalies above threshold. Data completeness 92.9% (13/14 probes returned data). History depth: 87 prior runs.

## Anomalies

Nothing outside the configured thresholds or the statistical baseline.

## Network performance

| Metric | Value |
| --- | --- |
| Health | ok |
| Epoch | 1,103 |
| Epoch progress | 91.35% |
| Epoch time remaining (est.) | 4h 9m |
| Absolute slot | 476,890,616 |
| Block height | 454,901,943 |
| TPS (all) | 1,965.37 |
| TPS (non-vote) | 1,965.37 |
| TPS (30-sample mean) | 1,939.96 |
| Slot time | 216.60 ms |
| Block lag vs wall clock | 0s |
| Lifetime transactions | 569,445,205,474 |

## Validators

| Metric | Value |
| --- | --- |
| Active | 645 |
| Delinquent | 28 |
| Delinquent share of stake | 0.06% |
| Total active stake | 424.46M SOL |
| Nakamoto coefficient | 18 |
| Stake in top 10 | 24.78% |
| Stake in top 20 | 35.94% |
| Stake in top 50 | 56.40% |
| Median commission | 5.00% |
| Validators at 0% commission | 213 |
| Validators at 100% commission | 63 |

### Largest validators by active stake

| # | Node | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `HEL1USMZKAL2...` | 16.83M | 3.97% | 0.00% |
| 2 | `Fd7btgySsrju...` | 16.05M | 3.78% | 7.00% |
| 3 | `DRpbCBMxVnDK...` | 11.64M | 2.74% | 0.00% |
| 4 | `E1r4Psq84tHf...` | 10.15M | 2.39% | 0.00% |
| 5 | `7jtWrBuj9k2E...` | 9.93M | 2.34% | 10.00% |
| 6 | `JUPiTERkf97e...` | 9.62M | 2.27% | 5.00% |
| 7 | `C8Bey3LKVJHV...` | 9.18M | 2.16% | 7.00% |
| 8 | `EvnRmnMrd69k...` | 8.08M | 1.90% | 7.00% |
| 9 | `Awes4Tr6TX8J...` | 6.98M | 1.64% | 0.00% |
| 10 | `9eGrDohdNTAo...` | 6.74M | 1.59% | 5.00% |
| 11 | `5pPRHniefFjk...` | 6.28M | 1.48% | 5.00% |
| 12 | `5Cchr1XGEg7d...` | 5.99M | 1.41% | 10.00% |
| 13 | `GnC339vkyXRm...` | 4.87M | 1.15% | 7.00% |
| 14 | `9rkJMARqK6VB...` | 4.71M | 1.11% | 8.00% |
| 15 | `9jxgosAfHgHz...` | 4.48M | 1.05% | 100.00% |

### Largest delinquent validators

| Node | Stake (SOL) | Last vote |
| --- | --- | --- |
| `FGiEdzde7Fco...` | 129.23K | 476,394,437 |
| `BbCQMWnfxo4e...` | 35.47K | 474,335,999 |
| `ssx2rHZNVy6J...` | 34.77K | 475,199,999 |
| `BGAjnivVWqLq...` | 28.58K | 476,181,040 |
| `PAD9aPiKJGcb...` | 24.51K | 475,213,698 |
| `GZ4U21pYmFkC...` | 3.09K | 473,903,999 |
| `ByszyWdqC3rV...` | 2.27K | 473,749,295 |
| `DzLjgYbBhDN8...` | 2.24K | 326,553,475 |
| `4W3jdXyqhLCj...` | 665.45 | 476,055,053 |
| `EimgziyPcdpP...` | 305.37 | 475,793,801 |

## Economic indicators

| Metric | Value |
| --- | --- |
| SOL price | $66.67 |
| SOL 24h | -7.92% |
| SOL 7d | -5.57% |
| SOL 30d | -27.07% |
| Market cap | $39.50B |
| Spot volume 24h | $3.47B |
| Circulating supply | 592.89M SOL |
| Circulating share | 92.84% |
| DeFi TVL | $4.52B |
| TVL 24h | -2.94% |
| TVL 7d | -1.39% |
| Stablecoin supply | $12.40B |
| DEX volume 24h | $1.22B |
| DEX volume 7d | $6.84B |
| Chain fees 24h (REV proxy) | $7.16M |

_REV basis: DeFiLlama chain fees (24h). Proxy, not an official REV series._

## Upgrades and proposals

- **Alpenglow** - Consensus replacement (Votor + Rotor) targeting ~150ms finality, retiring the current TowerBFT vote-by-transaction design.
- **SIMD-0525** - Referenced in the brief as an upcoming change; tracked live from the solana-improvement-documents repository feed.
- **Firedancer** - Independent validator client from Jump; matters for client diversity and therefore for liveness risk.

SIMDs referenced in the last feed window: SIMD-0005, SIMD-0504, SIMD-0674, SIMD-0741, SIMD-0645, SIMD-0743, SIMD-0742, SIMD-0579, SIMD-0506, SIMD-0706, SIMD-0701

## Ecosystem news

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
- [Amend 0529: charge a flat cu first before execution (#707)](https://github.com/solana-foundation/solana-improvement-documents/commit/6cf17cb7138d3fac03f5b637c1fde91a00fb48fc)

## Not collected

Listing these explicitly is deliberate: a gap that is named is a gap a reader can reason about, and no number in this report is a guess standing in for one.

- **daily_active_addresses** - No key-free public endpoint. Available via Dune; enable with --dune-key.
- **tokenized_equity_volume** - Issuer-level breakdown (xStocks et al.) needs Dune or a vendor API.
- **mev_tips** - Jito tip data needs the Jito API; excluded to keep the run key-free.
- **ecosystem/https://solana.com/news/rss.xml** - probe failed: HTTP 429

---

Produced by solstate. Every figure above comes from a public endpoint that needs no API key. Source and freshness for each probe is in `report.json` under `collection.probes`.
