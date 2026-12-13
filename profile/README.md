# FormalChem

**Machine-checked formalization of chemistry in Lean 4.**

FormalChem is an open organization building reusable, kernel-verified definitions and theorems across theoretical, physical, computational, and mathematical chemistry in [Lean 4](https://lean-lang.org/) on top of [`mathlib`](https://github.com/leanprover-community/mathlib4).

The project is split into two primary repositories with distinct trust models and merge cadences, following the `mathlib ↔ Tau Ceti` pattern in the Lean ecosystem: a strictly audited, `mathlib`-grade core library (`chemlib`) and an open human + AI-agent research and incubation platform (`FormalChem`) built on top of it.

- **Portal & catalog**: [formalchem.github.io/website](https://formalchem.github.io/website/)
- **Toolchain**: Lean `v4.36.0`, `mathlib` pinned at `v4.36.0`
- **License**: Apache-2.0 across both primary repositories

---

## Primary repositories

| | [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib) | [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem) |
|---|---|---|
| **Role** | Strictly audited, `mathlib`-grade stable core library | Open human + AI-agent chemistry formalization and incubation platform |
| **Namespace** | `Chemlib.*` | `FormalChem.*`, `Papers/`, `Conjectures/`, `ComparatorChallenges/` |
| **Release tag** | **`v0.5.0` tag available** | **`v0.5.0` tag available** |
| **Dependencies** | `mathlib` only (no downward external dependency) | `chemlib@v0.5.0` + `mathlib` |
| **`v0.5.0` scope** | **136 core modules** across 21 scientific domains: **126 proved catalog entries** (**2,300 registered theorems**) + **12 shared `Chemlib.Foundations.Premises` declarations** | **385 incubation modules** in `FormalChem.*`, plus `Papers/` (8 suites), `Conjectures/` (15), and `ComparatorChallenges/` (8): **400 proved entries** (**8,762 kernel-verified theorems**) + **8 `statement_audited` entries** (**18 declarations**) |
| **Verification bar** | Zero `sorry`, `standard_only` axioms (`propext`, `Classical.choice`, `Quot.sound`), zero warnings under `weak.linter.mathlibStandardSet` + `warningAsError`, zero `lake lint` diagnostics, 100% dual-blind semantic audit coverage | Zero `sorry` and `standard_only` axioms on proved entries, automated CI checks, adversarial rubric review, and a public dual-blind semantic audit registry ([`docs/SEMANTIC_AUDIT.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/SEMANTIC_AUDIT.md)) preserving both passing verdicts and unresolved `needs_revision` records |
| **Merge cadence** | Slow, deliberate, human-gated (seven hard promotion criteria) | High-throughput, open to human researchers and AI coding agents |

Together, the two repositories hold **526 proved entries across 11,062 kernel-verified theorems**, plus **18 statement-audited declarations**. Because `chemlib` does not depend on `FormalChem/FormalChem`, reverse dependencies from the stable core into incubation or research code are impossible by construction.

Physical idealizations are represented as explicit typed premise structures rather than hidden prose: every premise-bearing structure in the core carries a same-file non-vacuity witness and a five-point `## ModelAssumptions` docstring, tracked in [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/chemlib/blob/v0.5.0/docs/ASSUMPTION_LEDGER.md).

---

## Quick install (`chemlib@v0.5.0`)

Most downstream Lean 4 projects only need the standalone audited core library [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib). Pin it by Git URL and tag in your `lakefile.toml` until Reservoir indexes `@FormalChem/chemlib`:

```toml
name = "my_project"
defaultTargets = ["MyProject"]

[[require]]
name = "chemlib"
git = "https://github.com/FormalChem/chemlib.git"
rev = "v0.5.0"

[[lean_lib]]
name = "MyProject"
```

Then import modules under `Chemlib.<Domain>.<Module>` (for example `Chemlib.Foundations.Units` or `Chemlib.Thermodynamics.OpenThermodynamics`). If you specifically need incubation modules not yet promoted into `chemlib`, see the installation table in [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem#install-and-mapping).

---

## Companion ecosystem repositories

- [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE) — PDE and reaction-diffusion companion library with an independent `TauCeti` dependency (does not depend on `FormalChem/FormalChem`).
- [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen) — Python and Lean 4 certificate, mechanism enumeration, and verification tooling built on `chemlib`.
- [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab) — Experimental application prototype.

---

## Contributing and governance

New modules, paper formalizations, conjectures, comparator challenges, and semantic audits start in **`FormalChem/FormalChem`** and are promoted into **`FormalChem/chemlib`** once they satisfy all seven core promotion criteria.

- **Contributor walkthrough**: [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md) in `FormalChem/FormalChem` — zero-credential guide for human researchers and AI coding agents.
- **Governance & promotion criteria**: [`FormalChem/FormalChem` `GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md) and [`FormalChem/chemlib` `GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md).
- **Organization standards**: [`CONTRIBUTING.md`](https://github.com/FormalChem/.github/blob/main/CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md), and [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md).
