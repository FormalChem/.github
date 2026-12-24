# Contributing to FormalChem

FormalChem welcomes contributions from chemists, mathematicians, Lean 4 formalizers, tooling
authors, and AI coding agents. All contributors — human or AI-assisted — are held to the same
verification, semantic-audit, and attribution standards.

## Choose the right repository

FormalChem separates its work into four layers: a reusable audited core, an open audited
platform, frontier research and companion proofs, and tooling and portal repositories. New core
modules and semantic audits start in [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem)
and are promoted upstream once they meet the core promotion criteria.

- **Layer 1 — Reusable Core: [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib)**
  Target `chemlib` only when promoting a matured, audited `FormalChem.*` module into the
  `Chemlib.*` namespace or fixing a scoped defect in an existing `Chemlib.*` module. Release
  `v0.26.0` contains **346 `Chemlib/` modules** (**324** non-barrel modules plus **22** domain
  `All.lean` entry points; **0** files over 800 lines), **312 proved catalog entries** (plus **5**
  retired historical entries), **6,107 kernel-verified theorems**, and **12 shared
  `Chemlib.Foundations.Premises` declarations** (**6,119 audited declarations** in total), all
  under 100% semantic-audit coverage with **0 `stale`** records (**230** `verified_faithful` /
  **82** `verified_with_caveats`). It carries **130 premise structures** (100% with non-vacuity
  witnesses), seven core interface groups spanning **65** modules and supplying **140** generic
  theorems, **137** `Premises` signature modules, and **14** `Examples/` modules, plus the
  `ChemlibTest/` regression suite and interactive [Blueprint portal](https://formalchem.github.io/chemlib/blueprint/). Read:
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/chemlib/blob/main/CONTRIBUTING.md) — promotion checklist, linter requirements, and clean-room review expectations.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md) — core ownership, seven promotion criteria, and upstream promotion protocol.
  - [`docs/SEMANTIC_AUDIT.md`](https://github.com/FormalChem/chemlib/blob/v0.26.0/docs/SEMANTIC_AUDIT.md) and [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/chemlib/blob/v0.26.0/docs/ASSUMPTION_LEDGER.md) — audit ledger and physical-premise ledger.
  - [`docs/API_MAP.md`](https://github.com/FormalChem/chemlib/blob/v0.26.0/docs/API_MAP.md) — map of import surfaces, core typeclasses, SI units, proof automation, domains, and tutorials.

- **Layer 2 — Audited Platform: [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem)**
  Start here by default for new core modules and semantic audits. Every registered `FormalChem.*`
  module (one catalog entry per registered module; a single module may export multiple theorems)
  belongs to this repository, which currently holds **274** proved `core_library` entries across
  **5,920** kernel-verified theorems (plus **91** entries promoted to `chemlib`: 31 in `v0.21.0`,
  30 in `v0.24.0`, and 30 in `v0.25.0`) in **314 Lean modules** across **20 active domains**
  (**22** registered namespaces), built on `chemlib@v0.26.0`, with 100% semantic-audit coverage
  and **0 `stale`** records (**62** `verified_faithful` / **212** `verified_with_caveats`). Its
  **96 premise structures across 78 modules** all have same-file non-vacuity witnesses, and all
  **78 / 78** premise-bearing modules carry the five-point `## ModelAssumptions` docstring. Every
  module stays within the 800-line ceiling with no bare `import Mathlib.Tactic`, enforced with
  fail-closed `support_paths` closure and `hard_max_file_lines = 800`. No tracked roadmap tasks
  remain open, and three standalone Mathlib upstream PR drafts live under
  `roadmap/mathlib_upstream/`. The repository also ships a Blueprint generator
  (`scripts/build_blueprint.py`, `blueprint/`) and a PR compile-heartbeat regression monitor
  (`scripts/profile_heartbeats.py`, `catalog/perf_budgets.json`). Read:
  - [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md) — end-to-end contributor guide.
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/FormalChem/blob/main/CONTRIBUTING.md) — pull-request checklist and local verification commands.
  - [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md) — cooperative concurrency rules for shared work.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md) — roles, ownership zones, and the seven core promotion criteria.
  - [`DECISION_MAKING.md`](https://github.com/FormalChem/FormalChem/blob/main/DECISION_MAKING.md) — decision tiers and merge authority.
  - [`review/README.md`](https://github.com/FormalChem/FormalChem/blob/main/review/README.md) — the adversarial PR review system.
  - [`roadmap/README.md`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/README.md) and [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml) — curated research specifications; all tracked tasks are currently closed, with standalone Mathlib upstream PR drafts under `roadmap/mathlib_upstream/`.
  - [`docs/AI-POLICY.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/AI-POLICY.md) — mandatory integrity contract for AI-assisted formalization.
  - [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/ASSUMPTION_LEDGER.md) — the platform's premise ledger.

  Together, the two core repositories at `chemlib@v0.26.0` and current `FormalChem` `main` hold
  **586 proved entries across 12,027 kernel-verified theorems** (**12,039 audited declarations**
  including the 12 shared `Chemlib.Foundations.Premises` declarations), with **292**
  `verified_faithful`, **294** `verified_with_caveats`, and **0 `stale`** records, plus **226**
  witnessed premise structures, and zero duplication between the two repositories.

- **Layer 3 — Frontier Research & Companion Proofs: [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) and [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE)**
  `FormalChem-Research` owns self-contained Lean 4 studies with compiled papers (`studies/`),
  frontier open conjectures (`lean/Conjectures/`), and comparator re-proof challenges
  (`lean/ComparatorChallenges/`): currently **21 studies** with **444 compiled paper pages** and
  **1,574 root Lake modules**, with 19 statement files byte-locked in
  `registry/statement_hashes.json`. It maintains its own `registry/formalization.yaml`, checking
  scripts (`scripts/check_statement_hashes.py`, `scripts/verify.py`), and catalog. It is pinned
  to `FormalChem/chemlib@v0.20.0` and `mathlib` directly and does not depend on
  `FormalChem/FormalChem`. Do not open study, conjecture, or comparator work against
  `FormalChem/FormalChem`. Follow that repository's `README.md`, `docs/GETTING_STARTED.md`,
  `docs/REPRODUCIBILITY.md`, and `docs/ARCHITECTURE.md`. `FormalChem-PDE` is the standalone
  continuum PDE library for three-dimensional many-body Coulomb quantum PDEs and density
  functional theory, built on `mathlib` and `TauCeti` independently of `FormalChem/FormalChem`;
  follow its own `README.md` and contribution guides.

- **Layer 4 — Tooling, Portal & Exploration: [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen), [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab), [`FormalChem/formalchem.github.io`](https://github.com/FormalChem/formalchem.github.io)**
  `FormalChemGen` holds compositional chemical mechanism discovery, mutation, and
  simulation-verification tooling built on `FormalChem` and `chemlib`; `FormalChemLab` holds
  experimental application prototypes bridging `FormalChem` and control theory with experimental
  chemistry; `formalchem.github.io` is the public portal and catalog at
  [https://formalchem.github.io/](https://formalchem.github.io/). Check each repository's own
  `README.md` and `CONTRIBUTING.md` (where present) for build and contribution conventions.

- **Concurrent work and task claims → [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem)**
  Claim an open task by commenting on its GitHub Issue in `FormalChem/FormalChem` (listed in
  [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml)),
  or use the built-in CLI in [`tools/worker/`](https://github.com/FormalChem/FormalChem/tree/main/tools/worker):

  ```bash
  uv tool install "git+https://github.com/FormalChem/FormalChem.git#subdirectory=tools/worker"
  formalchem claim acquire <TASK-ID>
  ```

  Claims are cooperative concurrency control, not a security boundary. Read
  [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md) before
  claiming work.

## Organization-wide baseline rules

1. **Zero `sorry`, standard axioms only**: Proved Lean declarations must compile with no `sorry`, `admit`, `axiom`, `unsafe`, `implemented_by`, `native_decide`, `import all`, `@[csimp]`, or `@[extern]`, and depend only on `propext`, `Classical.choice`, and `Quot.sound`.
2. **Assumptions are explicit data**: Physical idealizations and regime boundaries belong in typed premise structures with non-vacuity witnesses and `## ModelAssumptions` docstrings, never hidden in definitions or prose.
3. **Independent verification**: Proof generation and semantic auditing stay separate. Disclose AI assistance honestly and never present unrun checks or unverified external results as verified.
4. **Coordinated concurrency**: Follow [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md): claim shared tasks through the corresponding open Issue in `FormalChem/FormalChem` or with its built-in `tools/worker/` CLI, and include the required PR target marker.
5. **Community standards and security**: Participation is governed by the organization [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md). Report security or verification-integrity vulnerabilities privately following [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md); report mathematical or physical faithfulness bugs as public issues.
6. **Licensing**: Unless a repository explicitly states otherwise, contributions are accepted under the **Apache License 2.0**.
7. **Toolchain and cache**: Projects target Lean `v4.36.0` and `mathlib@v4.36.0`. Downstream projects depending on `chemlib@v0.26.0` can retrieve the released precompiled `.olean` cache with `lake exe chemlib-cache get`.
