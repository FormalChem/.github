# Contributing to FormalChem

FormalChem welcomes contributions from chemists, mathematicians, Lean 4 formalizers, tooling authors, and AI coding agents. All contributors — human or AI-assisted — are held to the same verification, semantic-audit, and attribution standards.

## Choose the right repository

FormalChem separates three formalization tracks — an open core platform, a companion research archive, and the strictly audited upstream core library — alongside the independent PDE track and the public portal; concurrent human and AI work is coordinated inside [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem).

- **New core modules and semantic audits → [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem)**
  Start here by default. Every registered `FormalChem.*` module (one catalog entry per registered module; a single module may export multiple theorems) belongs to this repository, which currently holds **362 proved `core_library` entries across 7,328 kernel-verified theorems**, built on `chemlib@v0.19.0`, with **100% dual-blind semantic audit coverage** and **0 `stale`** records. Read:
  - [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md) — zero-credential end-to-end contributor guide.
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/FormalChem/blob/main/CONTRIBUTING.md) — pull-request checklist and local verification commands.
  - [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md) — push-lease, target-marker, and cooperative concurrency rules.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md) — roles, ownership zones, and the seven core promotion criteria.
  - [`DECISION_MAKING.md`](https://github.com/FormalChem/FormalChem/blob/main/DECISION_MAKING.md) — decision tiers and merge authority.
  - [`review/README.md`](https://github.com/FormalChem/FormalChem/blob/main/review/README.md) — the two-stage adversarial PR review system.
  - [`roadmap/README.md`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/README.md) — maintainer-curated research specifications (3 active topics with `Suggested.lean` sketches) and **35 tracked tasks** in [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml).
  - [`docs/AI-POLICY.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/AI-POLICY.md) — mandatory integrity contract for AI-assisted formalization.

- **Accompanying paper suites, open conjectures, and comparator challenges → [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research)**
  Single-paper formalization suites (`lean/Papers/`), frontier open conjectures (`lean/Conjectures/`), and comparator re-proof challenges (`lean/ComparatorChallenges/`) are owned by this companion archive, which holds **31 research entries** (8 papers, 15 conjectures, 8 comparator challenges; **23 `proved` + 8 `statement_audited`**; **1,118 registered declarations**). It maintains its own `registry/formalization.yaml`, its own statement lock and checking script (`registry/statement_hashes.json`, `scripts/check_statement_hashes.py`), and its own audit archive (`docs/AUDIT_ARCHIVE.md`). It is pinned to `FormalChem/chemlib@v0.19.0` and `mathlib` directly; it does not depend on `FormalChem/FormalChem`. Do not open paper or conjecture work against `FormalChem/FormalChem`. Follow that repository's `README.md`, `docs/REPRODUCIBILITY.md`, and `docs/ARCHITECTURE.md`.

- **Audited core promotions and foundational core fixes → [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib)**
  Target `chemlib` only when promoting a matured, dual-blind-audited `FormalChem.*` module into the `Chemlib.*` namespace or fixing a scoped defect in an existing `Chemlib.*` module. Release `v0.19.0` contains **193 modules**, **175 proved catalog entries**, **3,338 kernel-verified theorems**, and **12 shared `Chemlib.Foundations.Premises` declarations**, all under 100% dual-blind semantic audit coverage. Read:
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/chemlib/blob/main/CONTRIBUTING.md) — promotion checklist, linter requirements, and clean-room review expectations.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md) — core ownership, seven promotion criteria, and upstream promotion protocol.
  - [`docs/SEMANTIC_AUDIT.md`](https://github.com/FormalChem/chemlib/blob/main/docs/SEMANTIC_AUDIT.md) and [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/chemlib/blob/main/docs/ASSUMPTION_LEDGER.md) — audit ledger and physical-premise ledger.

- **Concurrent work and task claims → [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem)**
  Claim an open task by commenting on the corresponding Issue (`#102`–`#126` and `#128`–`#137`, mirroring the **35 tracked tasks** in [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml); `TASK-15` / `#116` is closed following PR #155), or use the built-in CLI in [`tools/worker/`](https://github.com/FormalChem/FormalChem/tree/main/tools/worker):

  ```bash
  uv tool install "git+https://github.com/FormalChem/FormalChem.git#subdirectory=tools/worker"
  formalchem claim acquire TASK-01
  ```

  Claims are cooperative concurrency control, not a security boundary. Read [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md) before claiming work.

- **Companion repositories and portal** ([`FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE), [`FormalChemGen`](https://github.com/FormalChem/FormalChemGen), [`FormalChemLab`](https://github.com/FormalChem/FormalChemLab), [`formalchem.github.io`](https://github.com/FormalChem/formalchem.github.io))
  These are independent of the three tracks above: `FormalChem-PDE` is the standalone continuum PDE library for three-dimensional many-body Coulomb quantum PDEs and density functional theory (depending on `mathlib` and `TauCeti` rather than on `FormalChem/FormalChem`), `FormalChemGen` is the certificate, mechanism-enumeration, and verification tooling built on `chemlib`, `FormalChemLab` is the experimental application prototype, and `formalchem.github.io` is the public portal and catalog at [https://formalchem.github.io/](https://formalchem.github.io/). Check each repository's own `README.md` and `CONTRIBUTING.md` (where present) for build and contribution conventions.

## Organization-wide baseline rules

1. **Zero `sorry`, standard axioms only**: Proved Lean declarations must compile with no `sorry`, `admit`, `axiom`, `unsafe`, `implemented_by`, `native_decide`, `import all`, `@[csimp]`, or `@[extern]`, and depend only on `propext`, `Classical.choice`, and `Quot.sound`.
2. **Assumptions are explicit data**: Physical idealizations and regime boundaries belong in typed premise structures with non-vacuity witnesses and `## ModelAssumptions` docstrings, never hidden in definitions or prose.
3. **Independent verification**: Proof generation and semantic auditing stay separate. Disclose AI assistance honestly and never present unrun checks or unverified external results as verified.
4. **Coordinated concurrency**: Follow [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md): claim shared tasks by commenting on the corresponding Issue (`#102`–`#126`) in `FormalChem/FormalChem` or with its built-in `tools/worker/` CLI, and include the required PR target marker.
5. **Community standards and security**: Participation is governed by the organization [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md). Report security or verification-integrity vulnerabilities privately following [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md); report mathematical or physical faithfulness bugs as public issues.
6. **Licensing**: Unless a repository explicitly states otherwise, contributions are accepted under the **Apache License 2.0**.
