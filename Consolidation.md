# Consolidation into NeuroPulse.jl

[ADR 0002](https://github.com/rmems/TemporalFocus.jl/blob/main/docs/adr/0002-merge-temporalfocus-into-neuropulse.md) (Accepted, 2026-09-05, [#64](https://github.com/rmems/TemporalFocus.jl/pull/64)) makes `rmems/NeuroPulse.jl` the surviving package (UUID `b7e4c3f2-1d2e-4a5b-8c9d-0e1f2a3b4c5e`). TemporalFocus's attention, buffer and normalization code moves **into** NeuroPulse; this repo is then redirected and later archived, and the TemporalFocus UUID is retired.

ADR 0002 supersedes [ADR 0001](https://github.com/rmems/TemporalFocus.jl/blob/main/docs/adr/0001-consolidate-neuropulse-and-spikestream.md) from [#54](https://github.com/rmems/TemporalFocus.jl/pull/54), which had the direction reversed (NeuroPulse + SpikeStream into TemporalFocus). SpikeStream is an optional later step and doesn't block this merge.

```mermaid
flowchart LR
    TF["TemporalFocus.jl<br/>(this repo)"] -- "attention, buffers,<br/>normalization" --> NP["NeuroPulse.jl<br/>(surviving package)"]
    SS["SpikeStream.jl"] -. "optional, later" .-> NP
    TF -. "after import" .-> AR["redirect, then archive"]
```

**Status on `main`:** no source has moved out of this repo; it still ships the full API listed on [API](API). NeuroPulse.jl [#45](https://github.com/rmems/NeuroPulse.jl/pull/45) has since brought the attention code into NeuroPulse, so the README's "Do not import NeuroPulse or SpikeStream here … until the NeuroPulse import lands" wording is now behind. Tracking issue [#53](https://github.com/rmems/TemporalFocus.jl/issues/53) still describes the old direction, per the ADR.

## Overlap with NeuroPulse.jl

`docs/src/index.md` ([#72](https://github.com/rmems/TemporalFocus.jl/pull/72), `5f89b9f`) lists the names that exist in both trees. NeuroPulse vendors this package's attention surface as `NeuroPulse.Attention` and re-exports the same public names: `SpikeEvent`, `SpikeTrain`, `TemporalBuffer`, `prune!`, `temporal_weight`, `spike_attention_discrete`, `spike_attention_temporal`, `spike_attention_continuous`, `normalize_l1!`, and `normalize_max!`. The routing side (`ActivityRegion`, `RegionRouter`, `RoutingConfig`, `update_routing!`, `routing_diagnostics`, `adapt_leak!`, `save_state`, `load_state!`) exists only in NeuroPulse.

TemporalFocus does **not** depend on NeuroPulse. NeuroPulse isn't in the General registry and has no tags, so there's no usable `[compat]` entry, and importing it would invert ADR 0002. The plan in the docs is to keep the coincidence kernels here, refresh NeuroPulse's `src/attention/` from this tree when they drift, finish ADR 0002 in NeuroPulse, and never add `using NeuroPulse`.

**The two trees have already drifted.** The docs say the implementations "match aside from formatting", but NeuroPulse.jl [#61](https://github.com/rmems/NeuroPulse.jl/pull/61) (`e3c0da8`) added `NaN`/`Inf` checks to `prune!`, `normalize_l1!`, `normalize_max!`, `temporal_weight`, and the attention kernels, plus inclusive-threshold and empty-input handling. TemporalFocus `src/` at `5f89b9f` has none of those checks (no `isfinite` calls), so the same inputs can raise `ArgumentError` in NeuroPulse and pass through here.

