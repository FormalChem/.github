# Security and Verification-Integrity Policy

The FormalChem organization treats both **software/toolchain security** and **formal-verification soundness** as security-critical concerns. This policy applies across all public repositories under `https://github.com/FormalChem`, including the formalization repositories ([`FormalChem/chemlib`](https://github.com/FormalChem/chemlib), [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem), [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research)) and the collaboration repositories ([`FormalChem/FormalChemWorker`](https://github.com/FormalChem/FormalChemWorker), [`FormalChem/formalchem-claims`](https://github.com/FormalChem/formalchem-claims)).

## Supported versions

Security and soundness fixes target the active release lines:

| Repository | Supported branch / tag |
|---|---|
| [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib) | `v0.9.0` and `main` |
| [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem) | `main` |
| [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research) | Default branch (`main`) |
| [`FormalChem/FormalChemWorker`](https://github.com/FormalChem/FormalChemWorker) | Default branch (`main`) |
| [`FormalChem/formalchem-claims`](https://github.com/FormalChem/formalchem-claims) | Default branch (`main`) |
| Companion repositories (`FormalChem-PDE`, `FormalChemGen`, `FormalChemLab`, `formalchem.github.io`) | Default branch (`main`) |

## Scope

### 1. Software, CI, and supply-chain security vulnerabilities

Report privately if you find a security defect in:

- GitHub Actions workflows, CI scripts, or automation permissions (note that GitHub Actions is permanently disabled on `FormalChem/formalchem-claims`);
- Python verification, catalog, documentation, lease, or certificate tooling (such as `scripts/check_repo.py`, `scripts/docs_build.py`, `scripts/audit.py`, `scripts/get_cache.py`, `FormalChemWorker` utilities, or `FormalChemGen` utilities);
- Lease ref handling in `FormalChem/formalchem-claims` or `FormalChemWorker` that could overwrite or delete another participant's lease contrary to the documented compare-and-swap rules (leases remain a cooperative mechanism, not an authentication boundary);
- Lake, Lean, or Python dependency pins and supply-chain configuration (`lakefile.toml`, `lake-manifest.json`, `lean-toolchain`);
- Accidental exposure of credentials, tokens, or private data in repository history or build artifacts.

### 2. Formal-verification soundness and proof-integrity issues

Report privately if you find a way to bypass a repository's verification guarantees or compromise kernel soundness, including:

- Hidden axiom leaks in any `proved` declaration beyond the `standard_only` profile (`propext`, `Classical.choice`, `Quot.sound`);
- Escapes involving `sorry`, `admit`, `axiom`, `unsafe`, `implemented_by`, `native_decide`, `import all`, `@[csimp]`, or `@[extern]` that evade `scripts/check_repo.py` or `scripts/verify_axioms.sh`;
- Tampering vectors or bypasses affecting `scripts/statement_hashes.json` statement-immutability locks or `formalization.yaml` declaration verification in `FormalChem`, `chemlib`, or `FormalChem-Research` (which maintains its own `registry/statement_hashes.json` and `scripts/check_statement_hashes.py`);
- Tampering vectors or bypasses affecting the precompiled `.olean` release cache and its SHA-256 verification (`scripts/get_cache.py`) in `FormalChem/chemlib`;
- Lean kernel, elaboration, or linter-bypass exploits that allow an unverified or unsound declaration to pass CI in `chemlib` or `FormalChem`.

## How to report privately

**Do not open a public GitHub issue for security vulnerabilities or active verification-bypass exploits.** Use GitHub's private Security Advisories workflow for the affected repository:

- For [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem) (or cross-repository issues):  
  [Report a vulnerability in `FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem/security/advisories/new)
- For [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib):  
  [Report a vulnerability in `FormalChem/chemlib`](https://github.com/FormalChem/chemlib/security/advisories/new)
- For any other public FormalChem repository: navigate to **Security → Advisories → Report a vulnerability** on that repository.

### What to include

To help maintainers triage and reproduce the issue quickly, please include:

1. Affected repository, branch or tag, and commit SHA.
2. Exact reproduction steps, a minimal Lean file or script reproducing the bypass, and relevant command output (for example `scripts/verify_axioms.sh` or `scripts/check_repo.py`).
3. Assessment of impact (which declarations, workflows, or users are affected).
4. Any suggested remediation or mitigation, if known.

### What to expect

- Maintainers will review the advisory, confirm whether the issue reproduces, and coordinate remediation privately before public disclosure.
- For confirmed verification-integrity defects in `chemlib` or `FormalChem`, fixes are paired with a regression check or CI update and documented transparently in the commit history and release notes (and, where applicable, in `docs/SEMANTIC_AUDIT.md`).

## Mathematical and physical faithfulness bugs (use public issues)

Scientific and modeling defects — such as vacuous hypotheses, sign or unit errors, overly strong premises, unstated physical approximations, discrepancies with primary chemical literature, or `needs_revision` semantic-audit findings — are **not** security vulnerabilities and benefit from open peer scrutiny.

Please report those directly as **public GitHub Issues**:

- In [`FormalChem/FormalChem`](https://github.com/FormalChem/FormalChem/issues/new/choose) (using the `statement-or-doc-bug` template where applicable).
- In [`FormalChem/chemlib`](https://github.com/FormalChem/chemlib/issues/new/choose) for issues in audited core modules.
- In [`FormalChem/FormalChem-Research`](https://github.com/FormalChem/FormalChem-Research/issues/new/choose) for issues in paper suites, conjectures, or comparator challenges.
