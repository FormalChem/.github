# FormalChem

**Machine-checked formalization of chemistry in Lean 4.**

FormalChem is an open organization building reusable, kernel-verified definitions and theorems across theoretical, physical, computational, and mathematical chemistry in [Lean 4](https://lean-lang.org/) on top of [`mathlib`](https://github.com/leanprover-community/mathlib4).

The work is organized as three repositories with distinct trust models and merge cadences, following the `mathlib ↔ Tau Ceti` pattern in the Lean ecosystem: a strictly audited, `mathlib`-grade core library (`chemlib`), an open human + AI-agent core chemistry library (`FormalChem`) built on it, and a companion research repository (`FormalChem-Research`) carrying the paper, conjecture, and comparator tracks.

- **Portal & catalog**: [formalchem.github.io](https://formalchem.github.io/)
- **Toolchain**: Lean `v4.36.0`, `mathlib` pinned at `v4.36.0`
- **License**: Apache-2.0

---

## Primary repositories

| | [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib) | [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem) | [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) |
|---|---|---|---|
| **Role** | Strictly audited, `mathlib`-grade stable core library | Open human + AI-agent core chemistry formalization library | Companion research repository: paper suites, frontier conjectures, comparator challenges |
| **Namespace** | `Chemlib.*` | `FormalChem.*` | `Papers.*`, `Conjectures.*`, `ComparatorChallenges.*` |
| **Dependencies** | `mathlib` only (no downward external dependency) | `chemlib@v0.5.0` + `mathlib` | `chemlib@v0.5.0` + `mathlib` |
| **Release tag** | **`v0.5.0` tag available** | **`v0.5.0` tag available** | Tracked and released in its own repository |
| **`v0.5.0` snapshot** | **136 core modules** across 21 scientific domains: **126 proved catalog entries** (**2,300 registered theorems**) + **12 shared `Chemlib.Foundations.Premises` declarations** | **377 proved `core_library` entries** in `FormalChem.*` (**7,644 registered theorems**). The **31** `paper` / `conjecture` / `comparator` entries present at the same tag (8 paper suites, 15 conjectures, 8 comparator challenges; 23 proved and 8 `statement_audited`) now live in `FormalChem/FormalChem-Research` | The 31 catalog entries moved out of the `v0.5.0` tag, with its own `formalization.yaml`, its own statement lock and checking script, and frozen audit records |
| **Current `main`** | **137 core modules**, **127 proved catalog entries** (**2,341 registered theorems**), adding the typed `Chemlib.Foundations.DimensionalLaws` layer | **385 modules** in `FormalChem.*`, with **377 registered `core_library` entries** (**7,661 registered theorems**, 8 modules unregistered on `main`); it holds no `Papers/`, `Conjectures/`, or `ComparatorChallenges/` paths. A hardening change still under review registers all 385 modules (**385 entries / 7,748 theorems**) | Maintained on its own release and review cadence |
| **Verification bar** | Zero `sorry`, `standard_only` axioms (`propext`, `Classical.choice`, `Quot.sound`), zero warnings under `weak.linter.mathlibStandardSet` + `warningAsError`, zero `lake lint` diagnostics, 100% dual-blind semantic audit coverage | Zero `sorry` and `standard_only` axioms on proved entries, automated CI checks, adversarial rubric review, and a public dual-blind audit registry ([`docs/SEMANTIC_AUDIT.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/SEMANTIC_AUDIT.md)) preserving both passing verdicts and unresolved `needs_revision` records — **377 / 377 (100%)** registered entries audited on `main`, with the hardening change under review appending **52** fresh dual-blind records alongside **333** unchanged current records to reach **385 / 385** cumulative coverage (172 `verified_faithful`, 213 `verified_with_caveats`) | Independent dual-blind statement and proof review of every paper and conjecture track |
| **Merge cadence** | Slow, deliberate, human-gated (seven hard promotion criteria) | High-throughput, open to human researchers and AI coding agents | Research-paced |

Release figures, current-`main` figures, and figures from changes still under review are quoted separately and are not interchangeable. At the `v0.5.0` tag the two core repositories held **503 proved entries across 9,944 registered theorems**; the 31 paper, conjecture, and comparator entries of the same tag (23 proved, 8 `statement_audited`) have since moved to `FormalChem/FormalChem-Research`. On current `main` the core stack holds **504 proved entries across 10,002 kernel-verified theorems** (`chemlib`: 127 entries / 2,341 theorems; `FormalChem`: 377 entries / 7,661 theorems). Because `chemlib` does not depend on either downstream repository, reverse dependencies from the stable core into the open library or the research repository are impossible by construction.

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

Then import modules under `Chemlib.<Domain>.<Module>` (for example `Chemlib.Foundations.Units` or `Chemlib.Thermodynamics.OpenThermodynamics`). If you specifically need `FormalChem.*` core modules not yet promoted into `chemlib`, add `FormalChem/FormalChem` alongside it; see the installation table in [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem#install-and-mapping). Paper suites, conjectures, and comparator challenges are not part of either core package and live in [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research).

---

## Companion ecosystem repositories

- [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE) — Standalone continuum PDE library for three-dimensional many-body Coulomb quantum PDEs and density functional theory with an independent `TauCeti` dependency (does not depend on `FormalChem/FormalChem`).
- [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen) — Python and Lean 4 certificate, mechanism enumeration, and verification tooling built on `chemlib`.
- [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab) — Experimental application prototype.

---

## Contributing and governance

New core modules and semantic audits start in **`FormalChem/FormalChem`** and are promoted into **`FormalChem/chemlib`** once they satisfy all seven core promotion criteria. Paper suites, open conjectures, and comparator challenges belong to **`FormalChem/FormalChem-Research`** and follow that repository's own review process; they are not opened against the core library.

- **Contributor walkthrough**: [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md) in `FormalChem/FormalChem` — zero-credential guide for human researchers and AI coding agents.
- **Governance & promotion criteria**: [`FormalChem/FormalChem` `GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md) and [`FormalChem/chemlib` `GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md).
- **Research track**: the `README.md`, contribution guide, and audit records of [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research).
- **Organization standards**: [`CONTRIBUTING.md`](https://github.com/FormalChem/.github/blob/main/CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md), and [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md).
