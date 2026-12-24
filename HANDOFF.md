# HANDOFF: ML-gfx906

State on 2026-12-24. `AGENTS.md` has the repo's own rules.

## What this is

Fork of mixa3607/ML-gfx906: build scripts for ROCm, PyTorch, Maya, Strata and other ML software on gfx906. Default branch: `master`. There is no fork-only code, so syncs are clean.

## State

- `master` = `b294aca03`. PR 3 was merged 2026-12-24: upstream to `bf16498`, with maya v1.2.22 and strata v0.2.29.
- Both images were built and run on 2x MI50 on 2026-12-21:
  - maya v1.2.22 with GLM-5.3-Flash Maya-S: 14.7 t/s generation, 29.3 GiB on each card.
  - strata q4_lite with Qwen4-35B-A3B: 41.1 t/s generation and 797 t/s prefill. The mx llama.cpp fork does 59.8 and 1905 on the same file.

## Next tasks

1. Decide whether to move the live Maya from v1.1.81 (listed at about 10 t/s) to v1.2.22.
2. Do not spend time on Strata for daily models, llama.cpp is faster here.
3. Next sync: fetch upstream `master` and merge with a merge commit.

## Traps

- Run the build scripts with `STRATA_PUSH=0` / `MAYA_PUSH=0`, otherwise they try to push images.
- Maya is only worth it for giant MoE models that do not fit in VRAM.
- No IP addresses, server paths or tokens in this public repo.
