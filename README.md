# jinzi

**Independent undergraduate researcher — machine-verified mathematics, Lean 4 formalization, agent-driven proof workflows.**

I turn proofs into artifacts a kernel can check. My work sits at the intersection of formal mathematics (Lean 4 / Mathlib), spectral and matrix analysis, and research pipelines where LLM agents propose candidates and independent verifiers decide what is actually proved.

---

## Selected formal verification results

Verified by the **Lean 4.34.1** kernel with an offline **Comparator** check — no `sorry`, no custom axioms, only `propext` / `Quot.sound` / `Classical.choice`.

| Result | Domain | Score |
|---|---|---|
| Seven-colouring of the unit-distance plane (Hadwiger–Nelson) | combinatorics / geometry | **100 / 100** |
| Almost-sure spectrum of the 2D planar Anderson model | spectral theory | **100 / 100** |
| Forced free energy limit of honeycomb self-avoiding walks | statistical mechanics | **100 / 100** |
| Robust four-row matrix permanent inequality | matrix analysis | **100 / 100** |

## Riemann Hypothesis formalization

I work on compressing and restructuring the Alpöge Lean 4 formalization of the Riemann Hypothesis: splitting the development into core pillars and fast sub-pillars, then rebuilding each piece against a character budget while keeping the kernel check green.

- Best compact development so far: a **76k-character** proof scoring **70.33** on the Season 2 five-pillar rubric.
- Over thirty pillar-level submissions pass kernel verification, each kept deliberately small.
- **Nothing here is a proof of RH.** These are verified reductions and compression results; every claim on this page is scoped to what the checker accepted.

## Platform

On [Bohrium Playground](https://play.bohrium.com) (snapshot 2026-12-04): **rank 15 of 1,487**, **7,189.89 points** across 153 challenges — four of them at full marks.

Beyond formal verification I work on optimization, signal processing and quantitative-finance problems — some solved, some still in evaluation, all listed with their actual status rather than an edited highlight reel.

## What I am looking for

Compute and model access to push formal verification further: larger Lean developments, tighter proof compression, and automated proof search where the verifier — not the model — decides correctness.

## Links

- **Results & methods:** [lean4-formalization-portfolio](https://github.com/zxyymx213253830-glitch/lean4-formalization-portfolio)
- **Contact:** open an issue on any repo, or reach me via the email on my GitHub profile

---

<sub>中文简介：本科生独立研究者，方向为机器可验证数学 —— Lean 4 / Mathlib 形式化、谱理论与矩阵分析，以及"模型提出候选、验证器判定对错"的研究流水线。主页所列全部为内核机检通过的提交，未完成的部分如实标注为未完成。</sub>
