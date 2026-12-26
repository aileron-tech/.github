# Aileron Technologies

Aileron Technologies SAS (Aix-en-Provence, France) builds 100% on-premise verification and Digital Twin software for coding agents.

## Products

- **[Wingbox](https://github.com/aileron-tech/wingbox)** (`AGPL-3.0-only`): polyglot code graph and 37 deterministic quality gates across 8 families (20+ languages, 2.85 ms daemon).
- **[Aileron Solver](https://aileron-tech.com/aileron-solver)** & **Digital Twins**: computes system state, fills missing contracts, and verifies edits before merge (8.95 ms warm check, OTel drift loop).
- **Aileron Dynamics**: hybrid physics-ML predictive health modeling for industrial equipment telemetry.
- **[dwg2png](https://github.com/aileron-tech/dwg2png)** (`AGPL-3.0-only`): offline Rust pipeline for DWG, DXF, and SVG ingestion.

## Benchmarks (Dec 2026, Wingbox 0.32.0)

- **[Polyglot ArchBench](https://aileron-tech.com/aileron-solver) (3-model):** 36/36 (0.0% AVR) vs 7/36 baseline (87 violations).
- **SWE-rebench-V2 TS10 v4 (DeepSeek-V4.1-Flash):** 4/10 vs 1/10 baseline (0 false blocks, 0 pass-to-pass regressions).
- **Unseen regressions & patch safety:** 28/28 caught at 52.8 ms P50; 0/417 false blocks across 435 LLM patches (~8 ms/patch).
- **[Wingbox code-graph benchmarks](https://wingbox.dev/benchmarks):** reproducible pinned-commit runs across TypeScript, Python, Go, and Rust.

[aileron-tech.com](https://aileron-tech.com) · [wingbox.dev](https://wingbox.dev) · ceo@aileron-tech.fr
