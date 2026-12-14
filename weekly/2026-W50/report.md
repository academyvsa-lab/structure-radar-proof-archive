# Weekly System Performance Report
Week: 2026-W50
Window: 2026-12-07 00:00:00 to 2026-12-14 00:00:00 (UTC)
Generated: 2026-12-14 00:00:00 (UTC)

## 1. Execution Status
- Target Hits: 287
- Stop Hits: 117
- Expired: 8
- Open: 61
- Ambiguous: 0

Resolved (target or stop): 404
Terminal (target/stop/expired): 412

## 2. Realized Trade Performance (resolved only)
Wins: 287
Losses: 117
Win rate: 0.710 (287/404)

T1 reached: 287
T2 reached: 0

Avg RR to T1: 3.5244988344988344 (n=429)
Avg RR to T2: 6.623216783216783 (n=429)

## 3. Validation Performance Block v2
Resolution timing:
- Median time to resolution: 54m
- Average time to resolution: 6.8h
- Fastest resolution: 4m
- Slowest resolution: 4.0d
- Longest open age: 7.0d

Stability:
- Max consecutive losses: 4
- Max consecutive wins: 20
- Unmapped status events (debug): 18762

## 4. Market Breakdown
- crypto: total 334 | target_hits 203 | stop_hits 75 | expired 0 | open 56
- equities: total 139 | target_hits 84 | stop_hits 42 | expired 8 | open 5

## 5. Tier Distribution
- pro: total 426 | target_hits 251 | stop_hits 107 | expired 8 | open 60
- starter: total 47 | target_hits 36 | stop_hits 10 | expired 0 | open 1

## 6. Setup-Type Performance
| setup_type | total | resolved | win_rate | t2_rate |
|---|---:|---:|---:|---:|
| Break + Retest | 311 | 288 | 74.7% | 0.0% |
| Liquidity Sweep + Reclaim | 162 | 116 | 62.1% | 0.0% |

## 7. Timeframe Performance
| timeframe | total | resolved | win_rate |
|---|---:|---:|---:|
| H1 | 352 | 299 | 72.9% |
| H4 | 121 | 105 | 65.7% |

## Integrity
- ledger_slice_sha256: `405e594c64a0ad45a6b56785d21643f4c980df0497576a2915af8bd2aa7aa819`
- engine_version: `v2`
