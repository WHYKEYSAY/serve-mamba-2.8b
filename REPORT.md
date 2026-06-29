# mamba-2.8b — Mamba-2.8B (pure SSM)

`Mamba-2.8B (pure SSM)` at **Q4 (2.0 GB)**. Placement: **single 5090**. **Decode ~166.7 tok/s, 7/7 clean.** Pure Mamba selective state-space, NO attention, 2.8B.

## Decode throughput (7 workloads)
| Workload | decode tok/s |
|---|---|
| Free-form prose | 260.5 |
| Math / reasoning | 221.7 |
| JSON / structured | 220.1 |
| Chat / dialogue | 203.1 |
| Summarization | 111.9 |
| Translation (multilingual) | 81.6 |
| Code generation | 68.3 |
| **Average** | **~166.7** (prefill ~320) |

## Serving configuration
| Param | Value |
|---|---|
| Backend | llama.cpp build-master |
| Quant | Q4, 2.0 GB |
| Placement | single 5090 |

## Analysis — architecture
**Pure Mamba (selective state-space model) — NO attention at all**, and it loads on llama.cpp. Distinct from RWKV (RNN) and the Mamba2-*hybrids* (Falcon-H1/Granite): this is plain Mamba. Note the wide per-workload spread (68-260) — unlike the dead-flat RNN/SSM-hybrid curves, this small pure-Mamba's speed varies a lot with the token mix. Constant memory (state vector, no KV cache).

## Verdict
✅ **Works, 7/7 clean, ~166.7 tok/s.** Architecture exploration — another arch on the llama.cpp coverage map.

_2026-06-29 · llama.cpp · architecture exploration (off-work autonomous loop)._
