# Contributing to FormalChem

FormalChem welcomes contributions from chemists, mathematicians, Lean 4 formalizers, tooling authors, and AI coding agents. All contributors — human or AI-assisted — are held to the same verification, semantic-audit, and attribution standards.

## Choose the right repository

FormalChem separates three tracks: an open core chemistry library, a companion research repository, and the strictly audited upstream core library.

- **New core modules and semantic audits → [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem)**
  Start here by default. Every registered `FormalChem.*` module (one catalog entry per registered module; a single module may export multiple theorems) belongs to this repository. Read:
  - [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md) — zero-credential end-to-end contributor guide.
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/FormalChem/blob/main/CONTRIBUTING.md) — pull-request checklist and local verification commands.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md) — roles, ownership zones, and the seven core promotion criteria.
  - [`DECISION_MAKING.md`](https://github.com/FormalChem/FormalChem/blob/main/DECISION_MAKING.md) — decision tiers and merge authority.
  - [`docs/AI-POLICY.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/AI-POLICY.md) — mandatory integrity contract for AI-assisted formalization.

- **Accompanying paper suites, open conjectures, and comparator challenges → [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research)**
  Single-paper formalization suites (`Papers/`), frontier open conjectures (`Conjectures/`), and comparator re-proof challenges (`ComparatorChallenges/`) are owned by this companion repository, which maintains its own `formalization.yaml`, its own statement lock and checking script, and its own audit records. It depends on `FormalChem/chemlib@v0.5.0` and `mathlib` directly; it does not depend on `FormalChem/FormalChem`. Do not open paper or conjecture work against `FormalChem/FormalChem`. Follow that repository's own `README.md`, `CONTRIBUTING.md`, and governance records.

- **Audited core promotions and foundational core fixes → [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib)**
  Target `chemlib` only when promoting a matured, dual-blind-audited `FormalChem.*` module into the `Chemlib.*` namespace or fixing a scoped defect in an existing `Chemlib.*` module. Read:
  - [`CONTRIBUTING.md`](https://github.com/FormalChem/chemlib/blob/main/CONTRIBUTING.md) — promotion checklist, linter requirements, and clean-room review expectations.
  - [`GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md) — core ownership, seven promotion criteria, and upstream promotion protocol.

- **Companion repositories** ([`FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE), [`FormalChemGen`](https://github.com/FormalChem/FormalChemGen), [`FormalChemLab`](https://github.com/FormalChem/FormalChemLab))
  These are independent of the three tracks above: `FormalChem-PDE` is the standalone continuum PDE library for three-dimensional many-body Coulomb quantum PDEs and density functional theory (depending on `mathlib` and `TauCeti` rather than on `FormalChem/FormalChem`), `FormalChemGen` is the certificate, mechanism-enumeration, and verification tooling built on `chemlib`, and `FormalChemLab` is the experimental application prototype. Check each repository's own `README.md` and `CONTRIBUTING.md` (where present) for build and contribution conventions.

## Organization-wide baseline rules

1. **Zero `sorry`, standard axioms only**: Proved Lean declarations must compile with no `sorry`, `admit`, `axiom`, `unsafe`, `implemented_by`, `native_decide`, `import all`, `@[csimp]`, or `@[extern]`, and depend only on `propext`, `Classical.choice`, and `Quot.sound`.
2. **Assumptions are explicit data**: Physical idealizations and regime boundaries belong in typed premise structures with non-vacuity witnesses and `## ModelAssumptions` docstrings, never hidden in definitions or prose.
3. **Independent verification**: Proof generation and semantic auditing stay separate. Disclose AI assistance honestly and never present unrun checks or unverified external results as verified.
4. **Community standards and security**: Participation is governed by the organization [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md). Report security or verification-integrity vulnerabilities privately following [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md); report mathematical or physical faithfulness bugs as public issues.
5. **Licensing**: Unless a repository explicitly states otherwise, contributions are accepted under the **Apache License 2.0**.
