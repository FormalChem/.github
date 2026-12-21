# FormalChem

**Machine-checked formalization of chemistry in Lean 4.**

FormalChem is an open organization where human researchers and AI agents build reusable, kernel-verified definitions and theorems across theoretical, physical, computational, and mathematical chemistry in [Lean 4](https://lean-lang.org/) on top of [`mathlib`](https://github.com/leanprover-community/mathlib4).

The organization is structured as three layers of research repositories plus a public portal, with distinct trust models and merge cadences: a strictly audited core library (`chemlib`), an open human + AI formalization platform (`FormalChem`) built on it, and a companion research archive (`FormalChem-Research`) alongside the independent PDE track (`FormalChem-PDE`), published on `formalchem.github.io`. The core division follows the `mathlib ↔ downstream projects` pattern in the Lean ecosystem.

- **Portal & catalog**: [formalchem.github.io](https://formalchem.github.io/)
- **Core library API documentation**: [formalchem.github.io/chemlib](https://formalchem.github.io/chemlib/)
- **Toolchain**: Lean `v4.36.0`, `mathlib` pinned at `v4.36.0`
- **License**: Apache-2.0

---

## Organization repositories

### Core formalization and research

| | [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib) | [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem) | [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) |
|---|---|---|---|
| **Role** | Strictly audited, `mathlib`-grade stable core library | Open human + AI formalization platform with collaboration contract, 35 tracked tasks, and built-in CLI (`tools/worker/`) | Companion research archive (paper suites, frontier conjectures, comparator challenges), alongside the independent `FormalChem-PDE` track |
| **Namespace** | `Chemlib.*` | `FormalChem.*` | `Papers.*`, `Conjectures.*`, `ComparatorChallenges.*` |
| **Dependencies** | `mathlib` only (no downward external dependency) | `chemlib@v0.19.0` + `mathlib` | `chemlib@v0.19.0` + `mathlib` |
| **Release / status** | `v0.19.0` | Tracks `chemlib@v0.19.0` on `main` | Self-contained; released and reviewed in its own repository |
| **Scale** | **193 modules**; **175 proved catalog entries**; **3,338 kernel-verified theorems**; plus **12 shared `Chemlib.Foundations.Premises` declarations** | **362 proved `core_library` entries**; **7,328 kernel-verified theorems** | **31 research entries**: 8 papers, 15 frontier conjectures, 8 comparator challenges; **23 `proved` + 8 `statement_audited`**; **1,118 registered declarations** |
| **Verification bar** | Zero `sorry`, `standard_only` axioms (`propext`, `Classical.choice`, `Quot.sound`), zero warnings under `weak.linter.mathlibStandardSet` + `warningAsError`, zero `lake lint` diagnostics, 100% dual-blind semantic audit coverage (0 `stale`) | Zero `sorry` and `standard_only` axioms on proved entries, automated CI checks, adversarial PR review, 100% dual-blind semantic audit coverage (0 `stale`) | Independent dual-blind statement and proof review of every paper, conjecture, and comparator track |
| **Merge cadence** | Independent governance with proportional review, independent Public API and SemVer stability surfaces, and seven hard promotion criteria | High-throughput, open to human researchers and AI agents | Research-paced |

At `chemlib@v0.19.0` and current `FormalChem/FormalChem` `main`, the two core repositories together hold **537 proved entries across 10,666 kernel-verified theorems** (`chemlib`: 175 entries / 3,338 theorems; `FormalChem`: 362 entries / 7,328 theorems), plus the 12 shared `Chemlib.Foundations.Premises` declarations (**10,678 audited declarations** in total), with **100% dual-blind semantic audit coverage** and **0 `stale`** records (**253** `verified_faithful` and **284** `verified_with_caveats`: `chemlib` 115 / 60, `FormalChem` 138 / 224). Because `chemlib` does not depend on either downstream repository, reverse dependencies from the stable core into the open platform or the research archive are impossible by construction.

`chemlib@v0.19.0` ships a SHA-256-verified precompiled `.olean` cache on the matching GitHub Release (`scripts/get_cache.py`) and `doc-gen4` API documentation for all 193 modules at [https://formalchem.github.io/chemlib/](https://formalchem.github.io/chemlib/). Physical idealizations are represented as explicit typed premise structures rather than hidden prose: the core carries 97 premise structures, each with a same-file non-vacuity witness and a five-point `## ModelAssumptions` docstring, with 0 unconsumed `ModelAssumptions` boilerplate shells remaining. Under the `v0.19.0` policy, explicit scalar and predicate hypotheses require no boilerplate structure shell, while named and consumed premise structures retain non-empty witnesses and the five-point docstring; the inventory is tracked in [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/chemlib/blob/v0.19.0/docs/ASSUMPTION_LEDGER.md). `FormalChem/FormalChem` carries 110 premise structures across 93 modules, all with same-file witnesses and 0 unconsumed `ModelAssumptions` boilerplate shells.

### Collaboration infrastructure

Collaboration tooling lives in [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem): the collaboration contract in [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md), the two-stage adversarial PR review system in [`review/README.md`](https://github.com/FormalChem/FormalChem/blob/main/review/README.md), the maintainer-curated research specifications under [`roadmap/`](https://github.com/FormalChem/FormalChem/tree/main/roadmap) (3 active topics with non-compiled `Suggested.lean` type-signature sketches), and **35 tracked tasks** in [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml), tracked as GitHub Issues `#102`–`#126` and `#128`–`#137` (`TASK-15` / `#116` is closed following PR #155). The built-in CLI in [`tools/worker/`](https://github.com/FormalChem/FormalChem/tree/main/tools/worker) (`uv tool install "git+https://github.com/FormalChem/FormalChem.git#subdirectory=tools/worker"`, then `formalchem claim acquire TASK-01`) handles task claims; claiming is coordinated through issue comments on the corresponding open Issue (`#102`–`#126`, `#128`–`#137`) or through the CLI. Claims are a cooperative concurrency mechanism, not a security boundary.

---

## Quick install (`chemlib@v0.19.0`)

Most downstream Lean 4 projects only need the standalone audited core library [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib). Pin it by Git URL and tag in your `lakefile.toml` until Reservoir indexes `@FormalChem/chemlib`:

```toml
name = "my_project"
defaultTargets = ["MyProject"]

[[require]]
name = "chemlib"
git = "https://github.com/FormalChem/chemlib.git"
rev = "v0.19.0"

[[lean_lib]]
name = "MyProject"
```

Then import modules under `Chemlib.<Domain>.<Module>` (for example `Chemlib.Foundations.Units` or `Chemlib.Thermodynamics.OpenThermodynamics`). If you specifically need `FormalChem.*` core modules not yet promoted into `chemlib`, add `FormalChem/FormalChem` alongside it; see the installation table in [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem#install-and-mapping). Paper suites, conjectures, and comparator challenges are not part of either core package and live in [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research).

---

## Companion repositories and portal

- [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE) — Standalone continuum PDE library for three-dimensional many-body Coulomb quantum PDEs and density functional theory, built on `mathlib` and `TauCeti` independently of `FormalChem/FormalChem`.
- [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen) — Python and Lean 4 certificate, mechanism-enumeration, and verification tooling built on `chemlib`.
- [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab) — Experimental application prototype.
- [`FormalChem/formalchem.github.io`](https://github.com/FormalChem/formalchem.github.io) — Public portal and catalog at [https://formalchem.github.io/](https://formalchem.github.io/), including the 31 entries of `FormalChem/FormalChem-Research`.

---

## Contributing and governance

New core modules and semantic audits start in **`FormalChem/FormalChem`** and are promoted into **`FormalChem/chemlib`** once they satisfy all seven core promotion criteria. Paper suites, open conjectures, and comparator challenges belong to **`FormalChem/FormalChem-Research`** and follow that repository's own review process; they are not opened against the core library. Concurrent human and AI work is coordinated through the open task Issues (`#102`–`#126`, `#128`–`#137`) in **`FormalChem/FormalChem`** and its built-in `tools/worker/` CLI.

- **Contributor walkthrough**: [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md) in `FormalChem/FormalChem` — zero-credential guide for human researchers and AI coding agents.
- **Coordination contract**: [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md) and the claimable tasks in [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml).
- **Review system**: [`review/README.md`](https://github.com/FormalChem/FormalChem/blob/main/review/README.md) and [`docs/AI-POLICY.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/AI-POLICY.md).
- **Governance & promotion criteria**: [`FormalChem/FormalChem` `GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md) and [`FormalChem/chemlib` `GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md).
- **Research track**: the `README.md`, contribution guide, and audit records of [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research).
- **Organization standards**: [`CONTRIBUTING.md`](https://github.com/FormalChem/.github/blob/main/CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md), and [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md).
