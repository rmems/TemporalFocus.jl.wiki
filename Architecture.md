# Architecture

```text
src/
  TemporalFocus.jl   module, exports, include order
  types.jl           SpikeEvent, SpikeTrain, TemporalBuffer, prune!, equality/hash
  discrete.jl        shared checks (_check_positive_rows, _check_neuron_id, _apply_readout) + discrete kernel
  temporal.jl        temporal_weight + temporal kernel
  continuous.jl      windowed kernel over TemporalBuffers
  normalization.jl   normalize_l1!, normalize_max!
test/runtests.jl     unit + Random-based property tests
examples/            runnable scripts
experiments/         separate environment (see Experiments)
docs/                Documenter site + ADRs
benchmark/           run_benchmarks.jl with its own Project.toml
```

`discrete.jl` is included before `temporal.jl` and `continuous.jl` because it defines the private helpers they share.

## Flow of an attention call

```mermaid
flowchart TD
    A["kernel(src, ctx, readout; τ)"] --> B{"τ > 0?<br/>(temporal / continuous)"}
    B -- no --> E1["ArgumentError"]
    B -- yes --> C["n = size(readout, 1)<br/>_check_positive_rows"]
    C -- "n == 0" --> E1
    C --> D["attention = zeros(Float32, n)"]
    D --> F["for each source event"]
    F --> G{"source neuron_id in 1:n?"}
    G -- no --> E1
    G -- yes --> H["for each context event<br/>with the same neuron_id"]
    H --> I{"continuous only:<br/>abs(dt) <= min window?"}
    I -- no --> F
    I -- yes --> J["attention[id] += s.value * c.value * w<br/>(w = 1 or exp(-abs(dt)/τ))"]
    J --> F
    F -- done --> K["_apply_readout:<br/>transpose(readout) * attention"]
```

The loops are O(|source| × |context|) with no sorting or indexing by neuron.
