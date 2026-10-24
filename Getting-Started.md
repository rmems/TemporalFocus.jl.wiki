# Getting Started

The package has no runtime dependencies (`[deps]` in `Project.toml` is empty). Tests use only stdlib `Test`, `Random`, `Dates`, `TOML`.

```bash
git clone https://github.com/rmems/TemporalFocus.jl
cd TemporalFocus.jl
julia --project=. -e 'using Pkg; Pkg.test()'
```

CI (`.github/workflows/ci.yml`) runs the same tests on Julia 1.12 for pushes and PRs to `main`; `Documentation.yml` builds the Documenter site from `docs/`.

## Examples

Each script under `examples/` runs with `julia --project=. examples/<name>.jl`:

| Script | Shows |
|---|---|
| `discrete_attention.jl` | timing-free coincidence attention |
| `temporal_attention.jl` | how τ changes the decayed contribution for the same lag |
| `continuous_buffer.jl` | windowed attention over `TemporalBuffer`s and `prune!` |
| `normalize_readout.jl` | `normalize_l1!` / `normalize_max!` |

## Minimal use

```julia
using TemporalFocus
src = SpikeTrain([SpikeEvent(1, 0.10f0, 1.0f0)])
ctx = SpikeTrain([SpikeEvent(1, 0.30f0, 1.0f0)])
R = Float32[2 1; 0 3]            # one row per neuron
spike_attention_temporal(src, ctx, R; τ = 1.0f0)   # == transpose(R) * attention
```
