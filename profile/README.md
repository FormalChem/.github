# FormalChem

**Machine-checked formalization of chemistry in Lean 4.**

FormalChem is an open organization where human researchers and AI agents build reusable, kernel-verified definitions and theorems across theoretical, physical, computational, and mathematical chemistry in [Lean 4](https://lean-lang.org/) on top of [`mathlib`](https://github.com/leanprover-community/mathlib4).

The organization is arranged in four layers with distinct trust models and merge cadences:

| Layer | Repositories | Role |
|---|---|---|
| **Layer 1 — Reusable Core** | [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib) | Strictly audited, `mathlib`-grade stable core library (`Chemlib.*`); depends on `mathlib` only |
| **Layer 2 — Audited Platform** | [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem) | Open human + AI formalization platform (`FormalChem.*`) built on `chemlib`, with collaboration contract and built-in CLI (`tools/worker/`) |
| **Layer 3 — Frontier Research & Companion Proofs** | [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research), [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE) | Companion research archive of formalized studies, frontier conjectures, and comparator challenges; independent continuum PDE library built on `mathlib` and `TauCeti` |
| **Layer 4 — Tooling, Portal & Exploration** | [`FormalChem/formalchem.github.io`](https://github.com/FormalChem/formalchem.github.io), [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen), [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab) | Public portal and catalog; compositional mechanism discovery and verification tooling; experimental application prototypes |

The core division follows the `mathlib ↔ downstream projects` pattern in the Lean ecosystem: `chemlib` is the slow, human-gated, dual-blind audited foundation, and `FormalChem` is the faster, open platform that builds on it. Because `chemlib` depends on neither downstream repository, reverse dependencies from the stable core into the platform or research archives are impossible by construction.

- **Portal & catalog**: [formalchem.github.io](https://formalchem.github.io/)
- **Core library API map**: [`docs/API_MAP.md`](https://github.com/FormalChem/chemlib/blob/v0.24.0/docs/API_MAP.md) and API documentation at [formalchem.github.io/chemlib](https://formalchem.github.io/chemlib/)
- **Toolchain**: Lean `v4.36.0`, `mathlib` pinned at `v4.36.0`
- **License**: Apache-2.0

---

## Organization repositories

### Core formalization and research

| | [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib) | [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem) | [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) |
|---|---|---|---|
| **Layer** | Layer 1 — Reusable Core | Layer 2 — Audited Platform | Layer 3 — Frontier Research & Companion Proofs |
| **Role** | Strictly audited, `mathlib`-grade stable core library | Open human + AI formalization platform with collaboration contract, 12 open tasks, and built-in CLI (`tools/worker/`) | Companion research archive: 21 self-contained studies with compiled papers, frontier conjectures, and comparator challenges |
| **Namespace** | `Chemlib.*` | `FormalChem.*` | `Papers.*`, `Conjectures.*`, `ComparatorChallenges.*`, plus vendored `GAC.*` |
| **Dependencies** | `mathlib` only (no downward external dependency) | `chemlib@v0.24.0` + `mathlib` | `chemlib@v0.20.0` + `mathlib` |
| **Release / status** | `v0.24.0` | Tracks `chemlib@v0.24.0` on `main` | Self-contained; released and reviewed in its own repository |
| **Scale** | **296 `Chemlib/` modules** (**275** non-barrel modules plus 21 domain `All.lean` entry points, 0 files over 800 lines) plus the root facade `Chemlib.lean`; **263 proved catalog entries** (plus **5** retired historical entries); **5,300 kernel-verified theorems**; plus **12 shared `Chemlib.Foundations.Premises` declarations** (**5,312 audited declarations**) | **301 proved `core_library` entries** (plus **61** promoted to `chemlib`: 31 in `v0.21.0` and 30 in `v0.24.0`); **6,387 kernel-verified theorems**; **301 Lean modules** across **20 active domains** (`22` registered namespaces) | **21 studies** with **444 compiled paper pages** and **1,503 root `lean/` Lake modules** (`Papers`, `Conjectures`, `ComparatorChallenges`) plus **71 vendored `GACPersistence` modules** (**1,574 root Lake modules** in total); 19 statement files byte-locked in `registry/statement_hashes.json` |
| **Verification bar** | Zero `sorry`, `standard_only` axioms (`propext`, `Classical.choice`, `Quot.sound`), zero warnings under `weak.linter.mathlibStandardSet` + `warningAsError`, zero `lake lint` diagnostics, 100% dual-blind semantic audit coverage (0 `stale`) | Zero `sorry` and `standard_only` axioms on proved entries, automated CI checks, adversarial PR review, 100% dual-blind semantic audit coverage (0 `stale`) | Independent dual-blind statement and proof review of every study, conjecture, and comparator track; every kernel-checked theorem uses only the standard axioms |
| **Merge cadence** | Independent governance with proportional review, independent Public API and SemVer stability surfaces, and seven hard promotion criteria | High-throughput, open to human researchers and AI agents | Research-paced |

At `chemlib@v0.24.0` and current `FormalChem/FormalChem` `main`, the two core repositories together hold **564 proved entries across 11,687 kernel-verified theorems** (`chemlib`: 263 entries / 5,300 theorems; `FormalChem`: 301 entries / 6,387 theorems), plus the 12 shared `Chemlib.Foundations.Premises` declarations (**11,699 audited declarations** in total), with **100% dual-blind semantic audit coverage** and **0 `stale`** records (**284** `verified_faithful` and **280** `verified_with_caveats`: `chemlib` 195 / 68, `FormalChem` 89 / 212).

`chemlib@v0.24.0` ships a SHA-256-verified precompiled `.olean` cache on the matching GitHub Release, retrievable with `lake exe chemlib-cache get` (or `scripts/get_cache.py`), and `doc-gen4` API documentation for all 296 modules at [https://formalchem.github.io/chemlib/](https://formalchem.github.io/chemlib/). A bilingual API map covers import surfaces, core typeclasses, SI units, proof automation, domains, and tutorials at [`docs/API_MAP.md`](https://github.com/FormalChem/chemlib/blob/v0.24.0/docs/API_MAP.md). The library provides four core chemistry typeclasses (`AdsorptionIsotherm`, `ActivatedRateLaw`, `EquationOfState`, `CanonicalEnsemble`) in pure interface modules decoupled from concrete carriers (`EquationOfState` alone spans 11 instance modules, 16 instances, and 12 domain consumers), `Premises` adopted in 128 signature-level modules, 27 multi-domain `Quantity` modules across 12 domains, and downstream proof automation through `Chemlib.Meta.FunProp` and `Chemlib.Meta.Positivity`. Physical idealizations are represented as explicit typed premise structures rather than hidden prose: the core carries **125 premise structures**, each with a same-file non-vacuity witness and a five-point `## ModelAssumptions` docstring, with 0 unconsumed `ModelAssumptions` boilerplate shells remaining; the inventory is tracked in [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/chemlib/blob/v0.24.0/docs/ASSUMPTION_LEDGER.md). `FormalChem/FormalChem` carries **101 premise structures across 84 modules**, all **101/101** with same-file witnesses and 0 unconsumed `ModelAssumptions` boilerplate shells; its ledger is [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/ASSUMPTION_LEDGER.md).

Both core repositories have completed a travel-light reset: pre-v0.20 historical migration material is archived at immutable Git commits (`52b80830` in `chemlib`, `588c7f89` in `FormalChem`), and each active audit ledger is compacted onto a single `SA-BASELINE-COMPACT-v1` baseline so routine validation stays standalone and lightweight.

### Collaboration infrastructure

Collaboration tooling lives in [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem): the collaboration contract in [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md), the two-stage adversarial PR review system in [`review/README.md`](https://github.com/FormalChem/FormalChem/blob/main/review/README.md), the maintainer-curated research specifications under [`roadmap/`](https://github.com/FormalChem/FormalChem/tree/main/roadmap) (3 active topics with non-compiled `Suggested.lean` type-signature sketches), and **12 open tasks** (`TASK-04`–`TASK-10`, `TASK-12`, `TASK-13`, `TASK-21`–`TASK-23`, remaining from the original 35-task board) in [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml), tracked as GitHub Issues `#105`–`#111`, `#113`–`#114`, and `#122`–`#124`. The built-in CLI in [`tools/worker/`](https://github.com/FormalChem/FormalChem/tree/main/tools/worker) (`uv tool install "git+https://github.com/FormalChem/FormalChem.git#subdirectory=tools/worker"`, then `formalchem claim acquire TASK-04`) handles task claims; claiming is coordinated through issue comments on the corresponding open Issue (`#105`–`#111`, `#113`–`#114`, `#122`–`#124`) or through the CLI. Claims are a cooperative concurrency mechanism, not a security boundary.

---

## Quick install (`chemlib@v0.24.0`)

Most downstream Lean 4 projects only need the standalone audited core library [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib). Pin it by Git URL and tag in your `lakefile.toml` until Reservoir indexes `@FormalChem/chemlib`:

```toml
name = "my_project"
defaultTargets = ["MyProject"]

[[require]]
name = "chemlib"
git = "https://github.com/FormalChem/chemlib.git"
rev = "v0.24.0"

[[lean_lib]]
name = "MyProject"
```

Then import modules under `Chemlib.<Domain>.<Module>` (for example `Chemlib.Foundations.Units` or `Chemlib.Thermodynamics.OpenThermodynamics`), or `import Chemlib` to re-export all 21 domain barrels. To reuse the released precompiled `.olean` cache instead of rebuilding from source:

```bash
lake exe chemlib-cache get
```

If you specifically need `FormalChem.*` core modules not yet promoted into `chemlib`, add `FormalChem/FormalChem` alongside it; see the installation table in [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem#install-and-mapping). Studies, conjectures, and comparator challenges are not part of either core package and live in [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research).

---

## Companion repositories and portal

- [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) — Companion research archive of 21 self-contained Lean 4 studies, frontier open conjectures, and comparator challenges, pinned to `chemlib@v0.20.0`.
- [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE) — Standalone continuum PDE library for three-dimensional many-body Coulomb quantum PDEs and density functional theory, built on `mathlib` and `TauCeti` independently of `FormalChem/FormalChem`.
- [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen) — Compositional chemical mechanism discovery, mutation, and simulation-verification tooling built on `FormalChem` and `chemlib`.
- [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab) — Experimental application prototypes bridging `FormalChem` and control theory with experimental chemistry.
- [`FormalChem/formalchem.github.io`](https://github.com/FormalChem/formalchem.github.io) — Public portal and catalog at [https://formalchem.github.io/](https://formalchem.github.io/).

---

## Contributing and governance

New core modules and semantic audits start in **`FormalChem/FormalChem`** and are promoted into **`FormalChem/chemlib`** once they satisfy all seven core promotion criteria. Studies, open conjectures, and comparator challenges belong to **`FormalChem/FormalChem-Research`** and follow that repository's own review process; they are not opened against the core library. Concurrent human and AI work is coordinated through the open task Issues (`#105`–`#111`, `#113`–`#114`, `#122`–`#124`) in **`FormalChem/FormalChem`** and its built-in `tools/worker/` CLI.

- **Contributor walkthrough**: [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md) in `FormalChem/FormalChem` — zero-credential guide for human researchers and AI coding agents.
- **Coordination contract**: [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md) and the claimable tasks in [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml).
- **Review system**: [`review/README.md`](https://github.com/FormalChem/FormalChem/blob/main/review/README.md) and [`docs/AI-POLICY.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/AI-POLICY.md).
- **Governance & promotion criteria**: [`FormalChem/FormalChem` `GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md) and [`FormalChem/chemlib` `GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md).
- **Research track**: the `README.md`, contribution guide, and audit records of [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research).
- **Organization standards**: [`CONTRIBUTING.md`](https://github.com/FormalChem/.github/blob/main/CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md), and [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md).
