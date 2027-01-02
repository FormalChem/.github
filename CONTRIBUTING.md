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
  `v0.39.0` contains **504 `Chemlib/` Lean files** (**482** non-barrel modules plus **22** domain
  `All.lean` entry points, plus the root `Chemlib.lean`, giving **505** compiled modules; **0**
  files over 800 lines), **462 proved catalog entries** (plus **4** active `retired_entries` in
  `formalization.yaml` and **13** historical retired-entry audit records) with additive
  `canonical_id`, **9,376 registered theorems**, and **27 shared
  `Chemlib.Foundations.Premises` declarations** (**9,403 audited declarations** in total), all
  under 100% dual-blind semantic-audit coverage with **0 `stale`** records (**272**
  `verified_faithful` / **190** `verified_with_caveats`). It carries **121 witnessed premise
  structures** (100% with non-vacuity witnesses), **11** kernel-admitted core classes, **11,857**
  kernel theorems plus **108** separate `*_nonempty` witnesses, and **14** `Examples/` modules,
  plus the `ChemlibTest/` regression suite, the chemistry tactic stack, interactive
  [Blueprint portal](https://formalchem.github.io/chemlib/blueprint/), **18,110** public API
  declarations (**24,434** kernel type-index), and **146** public global `@[simp]` FQNs. It ships
  canonical Apache-2.0 `LICENSE` and root `NOTICE` provenance files (`licenseFiles = ["LICENSE", "NOTICE"]`).
  `chemlib` meets all **4 / 4** static Lean Reservoir inclusion checklist criteria (live indexing
  and crawl are external; canonical installs remain explicit `git` + `rev` tag pinning). CI
  enforces the fail-closed `scripts/api_compat.py --mode semver-minor` SemVer public-API gate,
  with the `v0.39.0`-stamped baseline recording the normalized kernel `type_sha256` of every
  public declaration and the exact FQN list of **146** public global `@[simp]` declarations
  (**0** removed and **0** changed declarations against the `v0.39.0` baseline). `v0.39.0` remains
  pre-`v1.0.0` pending external human domain-chemist review (**0 / 30** completed; 19 `FormalChem` and 11 `chemlib` entries queued in the cross-repo review queue) before the `v1.0.0`
  freeze. Read:
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/chemlib/blob/main/CONTRIBUTING.md) — promotion checklist, linter requirements, and clean-room review expectations.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md) — core ownership, seven promotion criteria, and upstream promotion protocol.
  - [`docs/SEMANTIC_AUDIT.md`](https://github.com/FormalChem/chemlib/blob/v0.39.0/docs/SEMANTIC_AUDIT.md) and [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/chemlib/blob/v0.39.0/docs/ASSUMPTION_LEDGER.md) — audit ledger and physical-premise ledger.
  - [`docs/API_MAP.md`](https://github.com/FormalChem/chemlib/blob/v0.39.0/docs/API_MAP.md) — map of import surfaces, core typeclasses, SI units, proof automation, domains, and tutorials.

- **Layer 2 — Audited Platform: [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem)**
  Start here by default for new core modules and semantic audits. Every registered `FormalChem.*`
  module (one catalog entry per registered module; a single module may export multiple theorems)
  belongs to this repository, which currently holds **268** proved `core_library` entries across
  **5,865** kernel-verified theorems (plus **111** entries promoted to `chemlib`: 31 in `v0.21.0`,
  30 in `v0.24.0`, 30 in `v0.25.0`, and 20 in `v0.27.0`) in **308 Lean 4.37.1 library modules**
  (plus the root `FormalChem.lean` facade) across **21 registered namespaces** (**20 active
  domains** plus the `Meta` infrastructure namespace), built on `chemlib@v0.39.0` with Lean
  `v4.37.1` and `mathlib@v4.37.1`, with 100% dual-blind semantic-audit coverage and **0 `stale`**
  records (**45** `verified_faithful` / **223** `verified_with_caveats`), pinned with **0 / 5,865**
  statement-fingerprint drift (`SA-MIGRATION-DEPS-v17`). Its **102 premise
  structures across 82 modules** all have same-file non-vacuity witnesses, and every library
  module carries a `## Physical Scope` docstring (five-point documentation on all premise-bearing
  modules). Every module stays within the 800-line ceiling with no bare `import Mathlib.Tactic`,
  enforced with fail-closed `support_paths` closure and `hard_max_file_lines = 800`, and the
  library maintains Lean 4.37 native module parity with strict Batteries linter parity
  (`mathlibStandardSet`, `warningAsError = true`, `longFile = 800`, `lake lint`, and **0**
  `maxHeartbeats` overrides). It ships **7** integration test modules under `FormalChemTest/` and
  **8** workflow examples under `Examples/`, a Blueprint generator (`scripts/build_blueprint.py`,
  `blueprint/`) with `doc-gen4` API documentation and a tagged `.olean` cache workflow, a sharded
  dual-blind audit ledger under `docs/audit_archive/` (five SHA-256-bound archive shards), and a
  PR compile-heartbeat regression monitor (`scripts/profile_heartbeats.py`,
  `catalog/perf_budgets.json`). The roadmap lists **11** claimable open tasks (`TASK-36`–`TASK-47`,
  excluding completed `TASK-42` and `TASK-43a`), and three standalone Mathlib upstream PR drafts
  live under `roadmap/mathlib_upstream/`. Read:
  - [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md) — end-to-end contributor guide.
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/FormalChem/blob/main/CONTRIBUTING.md) — pull-request checklist and local verification commands.
  - [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md) — cooperative concurrency rules for shared work.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md) — roles, ownership zones, and the seven core promotion criteria.
  - [`DECISION_MAKING.md`](https://github.com/FormalChem/FormalChem/blob/main/DECISION_MAKING.md) — decision tiers and merge authority.
  - [`review/README.md`](https://github.com/FormalChem/FormalChem/blob/main/review/README.md) — the adversarial PR review system.
  - [`roadmap/README.md`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/README.md) and [`roadmap/open_tasks.yaml`](https://github.com/FormalChem/FormalChem/blob/main/roadmap/open_tasks.yaml) — curated research specifications with **11** claimable open tasks (`TASK-36`–`TASK-47`, excluding completed `TASK-42`/`TASK-43a`), plus standalone Mathlib upstream PR drafts under `roadmap/mathlib_upstream/`.
  - [`docs/AI-POLICY.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/AI-POLICY.md) — mandatory integrity contract for AI-assisted formalization.
  - [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/ASSUMPTION_LEDGER.md) — the platform's premise ledger.

  Together, the two core repositories at `chemlib` `v0.39.0` and `FormalChem`
  `v0.14.0` hold **730 proved entries across 15,241 kernel-verified theorems** (**15,268 audited
  declarations** including the 27 shared `Chemlib.Foundations.Premises` declarations), with
  **317** `verified_faithful`, **413** `verified_with_caveats`, and **0 `stale`** records, plus
  **223** witnessed premise structures, **812** library Lean 4.37.1 source files (**504** + **308**,
  plus the two root facades, giving **814** compiled modules: **505** + **309**), and zero duplication between the two repositories (with `chemlib` alone exposing **18,110** public API declarations and **146** public global `@[simp]` FQNs under its `v0.39.0` SemVer baseline).

- **Layer 3 — Frontier Research & Companion Proofs: [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) and [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE)**
  `FormalChem-Research` owns self-contained Lean 4 studies with compiled papers (`studies/`),
  frontier open conjectures (`lean/Conjectures/`), and comparator re-proof challenges
  (`lean/ComparatorChallenges/`): currently **21 studies** with **444 compiled paper pages** and
  **1,574 root Lake modules**, with 19 statement files byte-locked in
  `registry/statement_hashes.json`. It maintains its own `registry/formalization.yaml`, checking
  scripts (`scripts/check_statement_hashes.py`, `scripts/verify.py`), and catalog. It is pinned
  to `FormalChem/chemlib@v0.20.0`, `mathlib@v4.36.0`, and Lean `v4.36.0`, and does not depend on
  `FormalChem/FormalChem`. Do not open study, conjecture, or comparator work against
  `FormalChem/FormalChem`. Follow that repository's `README.md`, `docs/GETTING_STARTED.md`,
  `docs/REPRODUCIBILITY.md`, and `docs/ARCHITECTURE.md`. `FormalChem-PDE` is the standalone
  continuum PDE library for three-dimensional many-body Coulomb quantum PDEs and density
  functional theory, built on `mathlib` and `TauCeti` independently of `FormalChem/FormalChem`;
  follow its own `README.md` and contribution guides.

- **Layer 4 — Tooling, Portal & Exploration: [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen), [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab), [`FormalChem/chemlib-physlib-bridge`](https://github.com/FormalChem/chemlib-physlib-bridge), [`FormalChem/formalchem.github.io`](https://github.com/FormalChem/formalchem.github.io)**
  `FormalChemGen` holds compositional chemical mechanism discovery, mutation, and
  simulation-verification tooling built on `FormalChem` and `chemlib`; `FormalChemLab` holds
  experimental application prototypes bridging `FormalChem` and control theory with experimental
  chemistry; `chemlib-physlib-bridge` `v0.1.1` is an Apache-2.0 Lean interoperability package
  with canonical `LICENSE` + `NOTICE`, **4** modules, and kernel-exact `Lean.collectAxioms` CI
  verification across all **41** public `standard_only` declarations bridging Chemlib's
  seven-dimensional ISQ quantities with PhysLib/Units (pinned to `chemlib@v0.39.0`, Physlib
  `cd4d4e0b`, `mathlib@v4.37.1`, and Lean `v4.37.1`); `formalchem.github.io` is the public portal and catalog at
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
2. **Assumptions are explicit data**: Physical idealizations and regime boundaries belong in typed premise structures with non-vacuity witnesses and `## Physical Scope` docstrings, never hidden in definitions or prose.
3. **Independent verification**: Proof generation and semantic auditing stay separate. Disclose AI assistance honestly and never present unrun checks or unverified external results as verified.
4. **Coordinated concurrency**: Follow [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md): claim shared tasks through the corresponding open Issue in `FormalChem/FormalChem` or with its built-in `tools/worker/` CLI, and include the required PR target marker.
5. **Community standards and security**: Participation is governed by the organization [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md). Report security or verification-integrity vulnerabilities privately following [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md); report mathematical or physical faithfulness bugs as public issues.
6. **Licensing**: Unless a repository explicitly states otherwise, contributions are accepted under the **Apache License 2.0**. This repository ships the canonical Apache-2.0 [`LICENSE`](https://github.com/FormalChem/.github/blob/main/LICENSE) (byte-identical to `chemlib`'s `LICENSE`); `chemlib` and `chemlib-physlib-bridge` also ship root `NOTICE` files for upstream attributions.
7. **Toolchain and cache**: Projects target Lean `v4.37.1` and `mathlib@v4.37.1` (`FormalChem-Research` remains on its own `v4.36.0` / `chemlib@v0.20.0` line). Downstream projects depending on `chemlib@v0.39.0` can retrieve the released precompiled `.olean` cache with `lake exe chemlib-cache get`.
