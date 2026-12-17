# Strix Halo local patch series

This branch adds three optional downstream patches on top of DeepRiver at commit `4da64f7`
(upstream DeepSeek-Flash-Server `main` at the time of the local build):

- `patches/local-deepriver-perf.patch`: DeepSeek-V4.1 Strix Halo performance tuning
  (BF16 multi-token tiling, expert GEMV scheduling/env toggles, decode-prefetch disable option,
  and expert-store eviction/ranking changes).
- `patches/local-deepriver-lora-fast.patch`: faster LoRA application path for the DeepSeek drafter.
- `patches/local-deepriver-construct.patch`: optional `DEEPRIVER_CONSTRUCT` prompt hook
  (read once per process; set to a text file to prepend a working protocol to chat renders).

`scripts/prepare-source.sh` applies these patches after the stock DeepRiver patch series.
Machine-specific configuration, model paths, systemd units and the updater script are intentionally
kept out of this public branch; see the local server installation for those.
