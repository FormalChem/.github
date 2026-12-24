# FormalChem

**Machine-checked formalization of chemistry in Lean 4.**

FormalChem is an open organization where human researchers and AI agents build reusable,
kernel-verified definitions and theorems across theoretical, physical, computational, and
mathematical chemistry in [Lean 4](https://lean-lang.org/) on top of
[`mathlib`](https://github.com/leanprover-community/mathlib4).

[Portal](https://formalchem.github.io/) · [API documentation](https://formalchem.github.io/chemlib/) · [Changelog](https://github.com/FormalChem/chemlib/blob/v0.26.0/CHANGELOG.md) · [Contributing](https://github.com/FormalChem/.github/blob/main/CONTRIBUTING.md) · Apache-2.0 · Lean 4.36.0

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
rev = "v0.26.0"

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
| [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem) | Open research and incubation platform built on `chemlib` | `FormalChem.*` | `chemlib@v0.26.0` + `mathlib` |
| [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) | Self-contained studies, frontier conjectures, and comparator challenges | `Papers.*`, `Conjectures.*`, `ComparatorChallenges.*`, vendored `GAC.*` | `chemlib@v0.20.0` + `mathlib` |

`chemlib` is the slow, human-gated foundation; `FormalChem` is the faster platform that builds on
it and promotes matured modules upstream once they meet the core promotion criteria. Because
`chemlib` depends on no downstream repository, reverse dependencies into the core are impossible
by construction.

Companion repositories:

- [`FormalChem/FormalChem-PDE`](https://github.com/FormalChem/FormalChem-PDE) — independent continuum PDE library built on `mathlib` and `TauCeti`
- [`FormalChem/FormalChemGen`](https://github.com/FormalChem/FormalChemGen) — compositional chemical mechanism discovery and verification tooling
- [`FormalChem/FormalChemLab`](https://github.com/FormalChem/FormalChemLab) — experimental application prototypes
- [`FormalChem/formalchem.github.io`](https://github.com/FormalChem/formalchem.github.io) — public portal and catalog

## Core stack at a glance

| Metric | `chemlib` (`v0.26.0`) | `FormalChem` | Combined |
|---|---:|---:|---:|
| Active catalog entries | **312** (+ 5 retired) | **274** (+ 91 promoted) | **586** |
| Registered theorems | **6,107** | **5,920** | **12,027** |
| Audited declarations | **6,119** (incl. 12 `Premises`) | **5,920** | **12,039** |
| `verified_faithful` | **230** | **62** | **292** |
| `verified_with_caveats` | **82** | **212** | **294** |
| `stale` | **0** | **0** | **0** |
| Witnessed premise structures | **130** | **96** across 78 modules | **226** |
| Lean modules | **346** (324 non-barrel + 22 `All.lean` barrels) | **314** across 20 active domains (22 namespaces) | — |

Both core repositories carry 100% semantic-audit coverage, zero `sorry`, standard axioms only, and
keep every module at or below 800 lines with no bare `import Mathlib.Tactic`. Across the two
repositories there is zero duplication: **91** `FormalChem` modules have been promoted into
`chemlib` (31 in `v0.21.0`, 30 in `v0.24.0`, 30 in `v0.25.0`).

- **Core interfaces.** Seven core interface groups span **65** modules and supply **140** generic
  theorems. `EquationOfState`, `CanonicalEnsemble`, `ActivatedRateLaw`, and `AdsorptionIsotherm`
  each fix the minimal carrier data of a model family, prove generic theorems once, and instantiate
  named carriers that inherit them.
- **Shared premises.** `Chemlib.Foundations.Premises` records physical state assumptions and
  appears in the public signatures of **137** modules. Every premise structure in both
  repositories has a non-vacuity witness, and all **78/78** premise-bearing `FormalChem` modules
  carry the five-point `## ModelAssumptions` docstring.
- **Dimensioned quantities.** `Chemlib.Foundations.Units` defines `Quantity d` indexed by
  rational SI dimensions, exact defining constants, and unit scales; **33** domain modules across
  **13** domains use `Quantity`.
- **Examples and verification.** **14** `Examples/` modules; the `ChemlibTest/` regression suite;
  interactive [Blueprint portal](https://formalchem.github.io/chemlib/blueprint/); and
  `FormalChem`'s Blueprint generator and PR compile-heartbeat regression monitor.
- **Proof automation.** `dim_eq`, `chemlib_simp`, `positivity` and `fun_prop` extensions, and
  `chemlib_auto` in `Chemlib.Meta.*`.

## Documentation and verification

- **Online API documentation**: [https://formalchem.github.io/chemlib/](https://formalchem.github.io/chemlib/)
- **Portal and catalog**: [https://formalchem.github.io/](https://formalchem.github.io/)
- [`CHANGELOG.md`](https://github.com/FormalChem/chemlib/blob/v0.26.0/CHANGELOG.md) — release history
- [`docs/API_MAP.md`](https://github.com/FormalChem/chemlib/blob/v0.26.0/docs/API_MAP.md) — import surfaces, core typeclasses, SI units, tactics, domains, and tutorials
- [`docs/ASSUMPTION_LEDGER.md`](https://github.com/FormalChem/chemlib/blob/v0.26.0/docs/ASSUMPTION_LEDGER.md) — every premise structure with its non-vacuity witness
- [`docs/SEMANTIC_AUDIT.md`](https://github.com/FormalChem/chemlib/blob/v0.26.0/docs/SEMANTIC_AUDIT.md) — the semantic audit ledger with verdicts and caveats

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
