# FormalChem

**Machine-checked formalization of chemistry in Lean 4.**

FormalChem is an open organization where human researchers and AI agents build reusable,
kernel-verified definitions and theorems across theoretical, physical, computational, and
mathematical chemistry in [Lean 4](https://lean-lang.org/) on top of
[`mathlib`](https://github.com/leanprover-community/mathlib4).

[Portal](https://formalchem.github.io/) · [API documentation](https://formalchem.github.io/chemlib/) · [Changelog](https://github.com/FormalChem/chemlib/blob/v0.38.0/CHANGELOG.md) · [Contributing](https://github.com/FormalChem/.github/blob/main/CONTRIBUTING.md) · Apache-2.0 · Lean 4.37.1

## Quick install

Most downstream Lean 4 projects only need the standalone audited core library
[`FormalChem/chemlib`](https://github.com/FormalChem/chemlib). Pin it by Git URL and tag in your
`lakefile.toml`:

```toml
name = "my_project"
defaultTargets = ["MyProject"]

[[require]]
name = "chemlib"
git = "https://github.com/FormalChem/chemlib.git"
rev = "v0.38.0"

[[lean_lib]]
name = "MyProject"
```

Fetch the prebuilt `mathlib` oleans with `lake exe cache get`, then install the released
precompiled `chemlib` artifacts with:

```bash
lake exe chemlib-cache get
```

Import modules under `Chemlib.<Domain>.<Module>` (for example `Chemlib.Foundations.Units` or
`Chemlib.Thermodynamics.OpenThermodynamics`), or `import Chemlib` to re-export all 22 barrels.

## Repositories

| Repository | Role | Namespace | Depends on |
|---|---|---|---|
| [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib) | Strictly audited, `mathlib`-grade stable core library | `Chemlib.*` | `mathlib` only |
| [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem) | Open research and incubation platform built on `chemlib` | `FormalChem.*` | `chemlib@v0.38.0` + `mathlib` |
| [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) | Self-contained studies, frontier conjectures, and comparator challenges | `Papers.*`, `Conjectures.*`, `ComparatorChallenges.*`, vendored `GAC.*` | `chemlib@v0.20.0` + `mathlib` |

`chemlib` is the slow, human-gated foundation; `FormalChem` is the faster platform that builds on
it and promotes matured modules upstream once they meet the core promotion criteria. Because
`chemlib` depends on no downstream repository, reverse dependencies into the core are impossible
by construction. `FormalChem-Research` is a standalone research archive pinned to
`chemlib@v0.20.0`, `mathlib@v4.36.0`, and Lean `v4.36.0`; it hosts **21** self-contained studies
with **444** compiled paper pages and **1,574** root Lake modules, with **19** statement files
byte-locked in `registry/statement_hashes.json`.

Companion repositories:

- [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE) — independent continuum PDE library built on `mathlib` and `TauCeti`
- [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen) — compositional chemical mechanism discovery and verification tooling
- [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab) — experimental application prototypes
- [`FormalChem/chemlib-physlib-bridge`](https://github.com/FormalChem/chemlib-physlib-bridge) — Apache-2.0 Lean interoperability package bridging Chemlib's seven-dimensional ISQ quantities with PhysLib/Units; 41 kernel-verified `standard_only` declarations and green CI
- [`FormalChem/formalchem.github.io`](https://github.com/FormalChem/formalchem.github.io) — public portal and catalog

## Core stack at a glance

| Metric | `chemlib` (`v0.38.0`) | `FormalChem` (`v0.13.0`) | Combined core ecosystem |
|---|---:|---:|---:|
| Active proved entries | **462** (+ **4** active `retired_entries`; **13** historical retired audit records) | **268** (+ **111** promoted) | **730** |
| Registered theorems | **9,376** | **5,865** | **15,241** |
| Audited declarations | **9,403** (incl. **27** `Premises`) | **5,865** | **15,268** |
| `verified_faithful` | **272** | **45** | **317** |
| `verified_with_caveats` | **190** | **223** | **413** |
| `stale` | **0** | **0** | **0** |
| Witnessed premise structures | **121** | **102** across 82 modules (**102/102**) | **223** |
| Core interface groups | **11** kernel-admitted core classes (3 former interfaces demoted to plain structures) | — | — |
| Lean modules | **505** compiled (482 non-barrel + 22 domain `All.lean` barrels + root `Chemlib.lean`) | **309** native modules (308 + root `FormalChem.lean`) across 21 registered namespaces (20 active domains + `Meta`) | **812** library Lean source files (504 + 308) |

Both core repositories run on Lean `v4.37.1` and `mathlib@v4.37.1`, carry 100% dual-blind
semantic-audit coverage, zero `sorry`, standard axioms only, and keep every module at or below
800 lines with no bare `import Mathlib.Tactic`. Across the two repositories there is zero
duplication: **111** `FormalChem` modules have been promoted into `chemlib` (31 in `v0.21.0`,
30 in `v0.24.0`, 30 in `v0.25.0`, 20 in `v0.27.0`). `chemlib` `v0.38.0` keeps the additive
`canonical_id` on all **462** catalog entries, proves **11,851** kernel theorems plus **107**
separate `*_nonempty` witnesses, and satisfies all **4 / 4** Lean Reservoir inclusion criteria.
Recent `chemlib` releases add a seven-dimensional ISQ quantity/unit system (`v0.36.0`),
cross-domain algebraic, variational, and dissipative abstractions with opt-in tactics
(`v0.37.0`), and pure-Mathlib continuum quantum chemistry and dynamics — closed semibounded
forms, essential spectrum, many-body density functional theory, and C0 semigroups — together
with a fail-closed `scripts/api_compat.py --mode semver-minor` CI gate (`v0.38.0`).
`FormalChem` `v0.13.0` keeps its dual-blind audit ledger in SHA-256-bound archive shards under
`docs/audit_archive/`.

- **Core interfaces.** **11** kernel-admitted core classes unify chemistry model families:
  `ChemicalMixture`, `ThermodynamicPhase`, `ReactionNetworkSystem`, `QuantumHamiltonianSystem`,
  `EquationOfState`, `CanonicalEnsemble`, `ActivatedRateLaw`, `AdsorptionIsotherm`,
  `StoichiometricSystem`, `LinearTransportLaw`, and `ReversibleInterface`. Each fixes the
  minimal carrier data of a model family, proves generic theorems once, and instantiates named
  carriers that inherit them.
- **Shared premises.** `Chemlib.Foundations.Premises` records physical state assumptions through
  **13** premise structures (**27** audited shared declarations); `chemlib` declares **121**
  witnessed premise structures in total, and `FormalChem` declares **102 / 102** witnessed premise
  structures across **82** modules.
- **Dimensioned quantities.** `Chemlib.Foundations.Units` defines `Quantity d` indexed by
  rational SI dimensions over the seven-element `Fintype BaseDimension`, exact defining
  constants, unit scales, rational `qpow` and dimensionless `rpow` powers, and `exp`/`log` on
  dimensionless quantities; `Chemlib.Foundations.UnitSystems` provides `UnitScale`, `dimScale`,
  `toUnits`/`ofUnits`, `reactionQuotient`, and `HasQuantityDerivAt`, and
  `Chemlib.Foundations.QuantityBridge` projects the `Premises.*` records to dimensioned
  quantities. `Chemlib.Meta` provides `dim_eq`, `dim_check`, `unit_convert`, `chemlib_simp`,
  `positivity`, and `fun_prop` extensions; [`chemlib-physlib-bridge`](https://github.com/FormalChem/chemlib-physlib-bridge)
  equates the seven-dimensional ISQ quantities with PhysLib units.
- **Examples and verification.** **14** `Examples/` modules and the `ChemlibTest/` regression
  suite in `chemlib`; **7** `FormalChemTest/` modules and **8** workflow examples in
  `FormalChem`; interactive [Blueprint portal](https://formalchem.github.io/chemlib/blueprint/),
  `doc-gen4` API documentation with a tagged `.olean` cache workflow, a fail-closed
  `scripts/api_compat.py --mode semver-minor` SemVer public-API gate, and `FormalChem`'s
  Blueprint generator and PR compile-heartbeat regression monitor.
- **Proof automation.** `dim_eq`, `dim_check`, `unit_convert`, `chemlib_simp`, `positivity` and
  `fun_prop` extensions, `chemlib_auto`, the chemistry tactic stack (`chemlib_pos`,
  `chemlib_units`, `chemlib_simp_all`, `chemlib_stoich`, `chemlib_thermo`, `chemlib_convert`,
  `chemlib_bound`, `chemlib_maxwell`, `chemlib_crn`, and `chemlib_interval`), and the opt-in
  abstraction tactics (`chemlib_legendre`, `chemlib_euler`, `chemlib_dissip`, `chemlib_balance`,
  and `chemlib_abstraction_simp`) with their opt-in `simp` attributes and `positivity`/`gcongr`/
  `fun_prop` rule sets.

## Documentation and verification

- **Online API documentation**: [https://formalchem.github.io/chemlib/](https://formalchem.github.io/chemlib/)
- **Portal and catalog**: [https://formalchem.github.io/](https://formalchem.github.io/)
- [`CHANGELOG.md`](https://github.com/FormalChem/chemlib/blob/v0.38.0/CHANGELOG.md) — release history
- [`docs/API_MAP.md`](https://github.com/FormalChem/chemlib/blob/v0.38.0/docs/API_MAP.md) — import surfaces, core typeclasses, SI units, tactics, domains, and tutorials
- [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/chemlib/blob/v0.38.0/docs/ASSUMPTION_LEDGER.md) — every premise structure with its non-vacuity witness
- [`docs/SEMANTIC_AUDIT.md`](https://github.com/FormalChem/chemlib/blob/v0.38.0/docs/SEMANTIC_AUDIT.md) — the semantic audit ledger with verdicts and caveats
- [`FormalChem` `docs/PROOFS.md`](https://github.com/FormalChem/FormalChem/blob/v0.13.0/docs/PROOFS.md) — kernel-verified proof index for the platform catalog
- [`FormalChem` `docs/SEMANTIC_AUDIT.md`](https://github.com/FormalChem/FormalChem/blob/v0.13.0/docs/SEMANTIC_AUDIT.md) — sharded dual-blind audit registry for the platform catalog

## Contributing and governance

New core modules and semantic audits start in **`FormalChem/FormalChem`** and are promoted into
**`FormalChem/chemlib`** once they satisfy all seven core promotion criteria. Studies, open
conjectures, and comparator challenges belong to **`FormalChem/FormalChem-Research`** and follow
that repository's own review process.

- **Organization guide**: [`CONTRIBUTING.md`](https://github.com/FormalChem/.github/blob/main/CONTRIBUTING.md)
- **Contributor walkthrough**: [`start.md`](https://github.com/FormalChem/FormalChem/blob/main/start.md)
- **Governance & promotion criteria**: [`chemlib` `GOVERNANCE.md`](https://github.com/FormalChem/chemlib/blob/main/GOVERNANCE.md) and [`FormalChem` `GOVERNANCE.md`](https://github.com/FormalChem/FormalChem/blob/main/GOVERNANCE.md)
- **Coordination and review**: [`COORDINATION.md`](https://github.com/FormalChem/FormalChem/blob/main/COORDINATION.md), [`review/README.md`](https://github.com/FormalChem/FormalChem/blob/main/review/README.md), and [`docs/AI-POLICY.md`](https://github.com/FormalChem/FormalChem/blob/main/docs/AI-POLICY.md)
- **Community standards**: [`CODE_OF_CONDUCT.md`](https://github.com/FormalChem/.github/blob/main/CODE_OF_CONDUCT.md) and [`SECURITY.md`](https://github.com/FormalChem/.github/blob/main/SECURITY.md)

## License

Apache-2.0. See [`LICENSE`](https://github.com/FormalChem/chemlib/blob/main/LICENSE).
