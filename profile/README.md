# Aileron Technologies

Aileron Technologies SAS (Aix-en-Provence, France) builds 100% on-premise verification, Digital Twin, and engineering ingestion software.

## Products

- **[Aileron IDE](https://github.com/aileron-tech/aileron-ide)** (`AGPL-3.0-only` + commercial): local deterministic verification (**[Aileron Solver](https://aileron-tech.com/aileron-solver)**) and executable **Digital Twins** (`Aileron Twins`) for any coding agent (8.95 ms warm check, OTel drift loop).
- **[Wingbox](https://github.com/aileron-tech/wingbox)** (`AGPL-3.0-only`): polyglot code graph and 37 deterministic quality gates across 8 families (20+ languages, 2.85 ms daemon).
- **[Aileron CAD](https://github.com/aileron-tech/aileron-cad)** (`AGPL-3.0-only`): offline Rust CAD, PCB, and 3D-print ingestion engine (DWG, DXF, SVG, STEP, KiCad, Gerber, Excellon, STL, 3MF, OBJ, G-code).
- **Aileron Dynamics**: hybrid physics-ML predictive health modeling for industrial equipment telemetry.

## Benchmarks (Dec 2026, Wingbox 0.32.0 / Aileron IDE)

- **[Polyglot ArchBench](https://aileron-tech.com/aileron-solver) (3-model):** 36/36 (0.0% AVR) vs 7/36 baseline (87 violations).
- **SWE-rebench-V2 TS10 v4 (DeepSeek-V4.1-Flash):** 4/10 vs 1/10 baseline (0 false blocks, 0 pass-to-pass regressions).
- **Unseen regressions & patch safety:** 28/28 caught at 52.8 ms P50; 0/417 false blocks across 435 LLM patches (~8 ms/patch).
- **[Wingbox code-graph benchmarks](https://wingbox.dev/benchmarks):** reproducible pinned-commit runs across TypeScript, Python, Go, and Rust.

[aileron-tech.com](https://aileron-tech.com) * [wingbox.dev](https://wingbox.dev) * contact@aileron-tech.fr
