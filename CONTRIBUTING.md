# Contributing to FormalChem

FormalChem welcomes contributions from chemists, mathematicians, Lean 4 formalizers, tooling authors, and AI coding agents. All contributors — human or AI-assisted — are held to the same verification, semantic-audit, and attribution standards.

## Choose the right repository

FormalChem separates its work into four layers — a reusable audited core, an open audited platform, frontier research and companion proofs, and tooling and portal repositories. Concurrent human and AI work is coordinated inside [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem).

- **Layer 1 — Reusable Core: [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib)**
  Target `chemlib` only when promoting a matured, dual-blind-audited `FormalChem.*` module into the `Chemlib.*` namespace or fixing a scoped defect in an existing `Chemlib.*` module. Release `v0.24.0` contains **296 `Chemlib/` modules** (**275** non-barrel modules plus 21 domain `All.lean` entry points, 0 files over 800 lines) plus the root facade `Chemlib.lean`, **263 proved catalog entries** (plus **5** retired historical entries), **5,300 kernel-verified theorems**, and **12 shared `Chemlib.Foundations.Premises` declarations** (**5,312 audited declarations** in total), all under 100% dual-blind semantic audit coverage with **0 `stale`** records (**195** `verified_faithful` / **68** `verified_with_caveats`). It carries **125 premise structures** (100% with nonempty witnesses, 0 unconsumed boilerplate shells), four core chemistry typeclass interfaces (`AdsorptionIsotherm`, `ActivatedRateLaw`, `EquationOfState`, `CanonicalEnsemble`) in pure interface modules decoupled from concrete carriers (`EquationOfState` alone spans 11 instance modules, 16 instances, and 12 domain consumers), `Premises` in 128 signature-level modules, 27 multi-domain `Quantity` modules across 12 domains, and 10 compiled `Examples/`. Read:
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/chemlib/blob/main/CONTRIBUTING.md) — promotion checklist, linter requirements, and clean-room review expectations.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md) — core ownership, seven promotion criteria, and upstream promotion protocol.
  - [`docs/SEMANTIC_AUDIT.md`](https://github.com/FormalChem/chemlib/blob/main/docs/SEMANTIC_AUDIT.md) and [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/chemlib/blob/main/docs/ASSUMPTION_LEDGER.md) — audit ledger and physical-premise ledger.
  - [`docs/API_MAP.md`](https://github.com/FormalChem/chemlib/blob/v0.24.0/docs/API_MAP.md) — bilingual map of import surfaces, core typeclasses, SI units, proof automation, domains, and tutorials.

- **Layer 2 — Audited Platform: [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem)**
  Start here by default for new core modules and semantic audits. Every registered `FormalChem.*` module (one catalog entry per registered module; a single module may export multiple theorems) belongs to this repository, which currently holds **301 proved `core_library` entries across 6,387 kernel-verified theorems** (plus **61** entries promoted to `chemlib`: 31 in `v0.21.0` and 30 in `v0.24.0`) in **301 Lean modules** across **20 active domains** (`22` registered namespaces), built on `chemlib@v0.24.0`, with **100% dual-blind semantic audit coverage** and **0 `stale`** records (**89** `verified_faithful` / **212** `verified_with_caveats`). Its **101 premise structures across 84 modules** all have same-file witnesses and 0 unconsumed boilerplate shells. Read:
  - [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md) — zero-credential end-to-end contributor guide.
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/FormalChem/blob/main/CONTRIBUTING.md) — pull-request checklist and local verification commands.
  - [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md) — push-lease, target-marker, and cooperative concurrency rules.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md) — roles, ownership zones, and the seven core promotion criteria.
  - [`DECISION_MAKING.md`](https://github.com/FormalChem/FormalChem/blob/main/DECISION_MAKING.md) — decision tiers and merge authority.
  - [`review/README.md`](https://github.com/FormalChem/FormalChem/blob/main/review/README.md) — the two-stage adversarial PR review system.
  - [`roadmap/README.md`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/README.md) — maintainer-curated research specifications (3 active topics with `Suggested.lean` sketches) and **12 open tasks** (`TASK-04`–`TASK-10`, `TASK-12`, `TASK-13`, `TASK-21`–`TASK-23`) remaining from the original 35-task board in [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml).
  - [`docs/AI-POLICY.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/AI-POLICY.md) — mandatory integrity contract for AI-assisted formalization.
  - [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/ASSUMPTION_LEDGER.md) — the platform's premise ledger.

  Together, the two core repositories at `chemlib@v0.24.0` and current `FormalChem` `main` hold **564 proved entries across 11,687 kernel-verified theorems** (**11,699 audited declarations** including the 12 shared `Chemlib.Foundations.Premises` declarations), with **284** `verified_faithful`, **280** `verified_with_caveats`, and **0 `stale`** records. Both repositories have completed a travel-light reset: pre-v0.20 historical material is archived at immutable commits (`52b80830` in `chemlib`, `588c7f89` in `FormalChem`), and each active audit ledger is anchored on `SA-BASELINE-COMPACT-v1`.

- **Layer 3 — Frontier Research & Companion Proofs: [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) and [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE)**
  `FormalChem-Research` owns self-contained Lean 4 studies with compiled papers (`studies/`), frontier open conjectures (`lean/Conjectures/`), and comparator re-proof challenges (`lean/ComparatorChallenges/`): currently **21 studies** with **444 compiled paper pages** and **1,574 root Lake modules**, with 19 statement files byte-locked in `registry/statement_hashes.json`. It maintains its own `registry/formalization.yaml`, checking scripts (`scripts/check_statement_hashes.py`, `scripts/verify.py`), and catalog. It is pinned to `FormalChem/chemlib@v0.20.0` and `mathlib` directly and does not depend on `FormalChem/FormalChem`. Do not open study, conjecture, or comparator work against `FormalChem/FormalChem`. Follow that repository's `README.md`, `docs/GETTING_STARTED.md`, `docs/REPRODUCIBILITY.md`, and `docs/ARCHITECTURE.md`. `FormalChem-PDE` is the standalone continuum PDE library for three-dimensional many-body Coulomb quantum PDEs and density functional theory, built on `mathlib` and `TauCeti` independently of `FormalChem/FormalChem`; follow its own `README.md` and contribution guides.

- **Layer 4 — Tooling, Portal & Exploration: [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen), [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab), [`FormalChem/formalchem.github.io`](https://github.com/FormalChem/formalchem.github.io)**
  `FormalChemGen` holds compositional chemical mechanism discovery, mutation, and simulation-verification tooling built on `FormalChem` and `chemlib`; `FormalChemLab` holds experimental application prototypes bridging `FormalChem` and control theory with experimental chemistry; `formalchem.github.io` is the public portal and catalog at [https://formalchem.github.io/](https://formalchem.github.io/). Check each repository's own `README.md` and `CONTRIBUTING.md` (where present) for build and contribution conventions.

- **Concurrent work and task claims → [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem)**
  Claim an open task by commenting on the corresponding Issue (`#105`–`#111`, `#113`–`#114`, and `#122`–`#124`, mirroring the **12 open tasks** `TASK-04`–`TASK-10`, `TASK-12`, `TASK-13`, and `TASK-21`–`TASK-23` in [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml); 23 of the original 35-task board are completed and closed), or use the built-in CLI in [`tools/worker/`](https://github.com/FormalChem/FormalChem/tree/main/tools/worker):

  ```bash
  uv tool install "git+https://github.com/FormalChem/FormalChem.git#subdirectory=tools/worker"
  formalchem claim acquire TASK-04
  ```

  Claims are cooperative concurrency control, not a security boundary. Read [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md) before claiming work.

## Organization-wide baseline rules

1. **Zero `sorry`, standard axioms only**: Proved Lean declarations must compile with no `sorry`, `admit`, `axiom`, `unsafe`, `implemented_by`, `native_decide`, `import all`, `@[csimp]`, or `@[extern]`, and depend only on `propext`, `Classical.choice`, and `Quot.sound`.
2. **Assumptions are explicit data**: Physical idealizations and regime boundaries belong in typed premise structures with non-vacuity witnesses and `## ModelAssumptions` docstrings, never hidden in definitions or prose.
3. **Independent verification**: Proof generation and semantic auditing stay separate. Disclose AI assistance honestly and never present unrun checks or unverified external results as verified.
4. **Coordinated concurrency**: Follow [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md): claim shared tasks by commenting on the corresponding Issue (`#105`–`#111`, `#113`–`#114`, `#122`–`#124`) in `FormalChem/FormalChem` or with its built-in `tools/worker/` CLI, and include the required PR target marker.
5. **Community standards and security**: Participation is governed by the organization [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md). Report security or verification-integrity vulnerabilities privately following [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md); report mathematical or physical faithfulness bugs as public issues.
6. **Licensing**: Unless a repository explicitly states otherwise, contributions are accepted under the **Apache License 2.0**.
7. **Toolchain and cache**: Projects target Lean `v4.36.0` and `mathlib@v4.36.0`. Downstream projects depending on `chemlib@v0.24.0` can retrieve the released precompiled `.olean` cache with `lake exe chemlib-cache get`.
