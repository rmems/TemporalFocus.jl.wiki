# TemporalFocus.jl wiki

![A strip of sequential observations passes behind a sharply defined focus window and emerges as a highlighted temporal pattern](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

**TemporalFocus.jl** is a small, dependency-free Julia package (v0.1.0, Julia ≥ 1.9, `MIT OR Apache-2.0`) of spike-native temporal attention primitives for the Spikenaut ecosystem. Everything works on `Float32` spike events and neuron-indexed readout matrices; there are no tokens, embeddings or plasticity rules here.

Written from `main` at [`793719c`](https://github.com/rmems/TemporalFocus.jl/commit/793719c).

## Pages

- [Getting Started](Getting-Started): install, run tests, run the examples.
- [API](API): types, attention kernels, weighting and normalization.
- [Architecture](Architecture): source layout and how an attention call flows.
- [Experiments](Experiments): the isolated `experiments/` environment.
- [Consolidation](Consolidation): ADR 0002, the plan to merge this package into NeuroPulse.jl.

## Scope

Owns spike events/trains/buffers, coincidence and decayed spike interaction, recency-weighted attention, L1/max normalization, and readout application. Does **not** own STDP or other plasticity, encoding/decoding, runtime scheduling, LLM/transformer concepts, or finance semantics (see `README.md`).

## Repository

<https://github.com/rmems/TemporalFocus.jl> · Docs: <https://rmems.github.io/TemporalFocus.jl/dev/>
