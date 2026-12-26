# Aileron Technologies

Aileron Technologies SAS (Aix-en-Provence, France) builds **Aileron IDE** (Integrated Deterministic Environment for Coding Agents) for 100% on-premise execution. Engineers define executable specifications, coding agents write the implementation, and Aileron verifies every edit locally without uploading source code.

## Products

| Component | License | Role |
|---|---|---|
| **[Wingbox](https://github.com/aileron-tech/wingbox)** | AGPL-3.0-only | Polyglot structural code graph, blast-radius analyzer, 37 deterministic quality gates across 8 families, 2.85 ms local daemon, MCP tools, and CI integrations (20+ languages). |
| **[Aileron Solver](https://aileron-tech.com/aileron-solver)** | Proprietary | Computes system state, fills missing contracts, verifies edits against executable specifications (8.95 ms warm contract check), and rolls back broken edits before merge. |
| **Aileron Twins** | Proprietary | Executable system state, virtualized runtime and industrial environments, and OpenTelemetry production-drift loop. |
| **Aileron Dynamics** | Proprietary | Hybrid physics-ML predictive health modeling for industrial equipment telemetry (non-aviation scope). |
| **[dwg2png](https://github.com/aileron-tech/dwg2png)** | AGPL-3.0-only | Offline Rust pipeline for DWG, DXF, and SVG ingestion: PNG previews, readable tiles, and position-referenced text extraction. |

## Verified Benchmarks (December 2026, Wingbox 0.32.0 / Aileron IDE)

- **Polyglot ArchBench (3-model run: Nemotron-3.5-Super-VL, DeepSeek-V4.1-Flash, Kimi-K2.7-Code):** 36/36 joint pass (0/36 violations, 0.0% AVR) vs 7/36 baseline (87 violations).
- **SWE-rebench-V2 TS10 v4 (DeepSeek-V4.1-Flash):** 4/10 vs 1/10 baseline (0 false blocks, 0 pass-to-pass regressions on verified tasks).
- **Unseen SWE regressions & LLM patch safety:** 28/28 (100%) unseen regressions caught at 52.8 ms P50; 0/417 false blocks across 435 LLM patches (~8 ms/patch).

## Links

- Website: https://aileron-tech.com
- Aileron Solver: https://aileron-tech.com/aileron-solver
- Wingbox docs & benchmarks: https://wingbox.dev
- Contact: ceo@aileron-tech.fr
