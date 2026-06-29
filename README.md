# serve-mamba-2.8b — how to serve **Mamba-2.8B (pure SSM)** efficiently (any GPU)

*A GPU-agnostic operations manual for one model. The reference tok/s is from one rig; the **recipe applies to any GPU**
— figure out your VRAM, then follow it.*

- **Architecture:** Pure Mamba selective state-space, NO attention, 2.8B
- **Fits in VRAM?** YES — Q4 ≈2 GB fits any card

## Recipe
**Single card, full residency** + `--jinja`. Pure Mamba (selective SSM) — no attention, no KV cache; constant memory. Loads on llama.cpp.

**Serving flags (llama.cpp):**
```
-ngl 99 -fa on --cache-type-k q8_0 --cache-type-v q8_0 --no-mmap --jinja
```

## Reference throughput
~167 tok/s, but WIDE per-workload spread (68-260) — pure-Mamba speed varies a lot with token mix, unlike the flat RNN curve.

## Failures → fixes
- Small/older base model; quality is modest. Arch demo more than a daily driver.

## Verdict
Proof pure-Mamba (no attention) serves on llama.cpp; constant memory, variable speed.

---
## The one decision: does it FIT in your VRAM?
Estimate size ≈ params × bytes/weight (Q4≈0.5, Q8≈1, FP16≈2 B/param) + KV + ~2–3 GB overhead.
- **Fits** → full GPU residency, **no offload**, single card if it fits on one → *bandwidth-bound, fast.*
- **Doesn't fit** → offload experts to RAM (use `-fit on`), keep the active path on GPU → *RAM-bandwidth-bound, slower.*

## Measure honestly
Use the server's **`/completion` decode timings** (`predicted_per_second`), greedy, cache off, multiple workloads —
NOT short OpenAI wall-time (it understates decode). See `bench_decode.py`.

## Files
- `REPORT.md` — the detailed benchmark (throughput · config · tuning-research+sources · analysis · failures), if present.
- `bench_decode.py` — honest decode-tok/s measurement (`/completion` timings).
- `launcher-entry.json` — a ready-to-paste config (name + serving flags) for whatever model server you run.

*Part of a per-model serving-playbook set.*
