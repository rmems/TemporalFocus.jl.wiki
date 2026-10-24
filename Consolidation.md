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
