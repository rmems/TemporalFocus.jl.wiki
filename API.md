# API

All exports are in `src/TemporalFocus.jl`. Values and times are stored as `Float32`.

## Types (`src/types.jl`)

| Type | Fields | Notes |
|---|---|---|
| `SpikeEvent(neuron_id, t, value=1.0f0)` | `neuron_id::Int`, `t::Float32`, `value::Float32` | 1-based neuron index |
| `SpikeTrain(events=SpikeEvent[])` | `events::Vector{SpikeEvent}` | vector order is kept |
| `TemporalBuffer(window, events=SpikeEvent[])` | `window::Float32`, `events::Vector{SpikeEvent}` | events are copied in |

All three define `==`, `isequal` and `hash` by content; `SpikeTrain` and `TemporalBuffer` also define `isempty` and `show`. `==` follows Float32 `==` (±0 equal, NaN unequal) while `isequal`/`hash` follow Julia's Set/Dict rules. Don't mutate a train or buffer while it is a `Dict` key or `Set` element, since its hash covers `events`.

`prune!(buffer, current_time)` keeps only events with `current_time - t <= buffer.window`, mutating in place and returning the buffer.

## Weighting (`src/temporal.jl`)

`temporal_weight(dt, τ) = exp(-abs(dt)/τ)` as `Float32` in `(0, 1]`. Throws `ArgumentError` unless `τ > 0`.

## Attention kernels

Each kernel builds an `attention::Vector{Float32}` of length `size(readout, 1)` and returns `transpose(readout) * attention`. For every source event, it adds `source.value * context.value * w` for each context event with the **same neuron id**:

| Kernel | Inputs | `w` | Extra rule |
|---|---|---|---|
| `spike_attention_discrete(src, ctx, R)` | `SpikeTrain`s | 1 | timing ignored |
| `spike_attention_temporal(src, ctx, R; τ=1)` | `SpikeTrain`s | `temporal_weight(src.t - ctx.t, τ)` | none |
| `spike_attention_continuous(src, ctx, R; τ=1)` | `TemporalBuffer`s | same as temporal | only pairs with `abs(dt) <= min(src.window, ctx.window)` |

Errors (`ArgumentError`): `R` has zero rows, a **source** `neuron_id` outside `1:size(R,1)`, or `τ <= 0` for the decayed kernels. Context events whose id doesn't match are simply skipped, so an out-of-range context id never errors.

## Normalization (`src/normalization.jl`)

- `normalize_l1!(w)` divides by `sum(w)` if it is positive, else leaves `w` alone.
- `normalize_max!(w)` divides by `maximum(w)` if it is positive, else leaves `w` alone.

Both take `AbstractVector{<:AbstractFloat}`, mutate in place and return `w`.
