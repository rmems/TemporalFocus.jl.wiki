# Experiments

`experiments/` is a separate Julia environment so plotting dependencies (CairoMakie 0.12–0.15) never enter the root package or `Pkg.test()` (see `experiments/README.md`).

```bash
julia --project=experiments -e 'using Pkg; Pkg.develop(path="."); Pkg.instantiate()'   # once
julia --project=experiments experiments/run_all.jl            # all
julia --project=experiments experiments/run_all.jl --list     # plan only
julia --project=experiments experiments/run_all.jl jitter_test
```

`run_all.jl` runs each script in its own Julia process in a fixed order, reports missing scripts as pending, then runs any other `*.jl` in the folder sorted by name. One failure doesn't stop the rest, but the runner exits non-zero if any failed.

Scripts on `main`: `harness_smoke`, `attention_spotlight`, `three_regimes`, `focus_under_fire`, `jitter_test`, `memory_gate`, `temporal_lens`; shared helpers live in `experiments/src/ExperimentUtils.jl`. Outputs go to `experiments/results/`.
