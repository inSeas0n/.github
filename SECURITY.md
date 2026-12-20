# Security & Responsible Disclosure Policy (`@inSeas0n`)

This account-wide security policy applies by default to all public and private repositories under [`@inSeas0n`](https://github.com/inSeas0n) that do not define a repository-specific `SECURITY.md` (for example, [`libcrux-codecert`](https://github.com/inSeas0n/libcrux-codecert/blob/main/SECURITY.md) defines its own campaign-specific policy).

## 1. Reporting Vulnerabilities, Proof Soundness Issues, or Specification Gaps

Please report security vulnerabilities, memory-safety bugs in native C++/CUDA/Rust/Go code, Lean 4 proof-soundness or TCB-boundary defects, or specification discrepancies **privately** rather than opening a public issue:

- **Private Email:** `jdendres93@gmail.com` (Jordan D. Endres, Independent Researcher · ORCID [`0009-0007-1081-324X`](https://orcid.org/0009-0007-1081-324X) · [`jordanendres.com`](https://jordanendres.com))
- **GitHub Private Vulnerability Reporting:** Use the repository's **Security -> Advisories -> Report a vulnerability** flow where enabled.

Please include the repository name, commit SHA or release tag, minimal reproduction or failing witness, and expected vs. observed behavior. Reports are triaged on a best-effort independent-researcher basis with acknowledgment targeted within 72 hours.

## 2. Defensive-Only Policy for Real-Code Verification & `BugInjection/` Suites

All formal-verification campaigns and `BugInjection/` non-vacuity regression suites under `@inSeas0n` are strictly defensive research artifacts:

- Historical CVEs and synthetic security mutants are evaluated exclusively inside isolated disposable temporary copies; upstream checkouts are read-only and never modified in place.
- Any previously unknown vulnerability discovered in a third-party upstream project is kept private and reported directly through the upstream maintainer's official `SECURITY.md` disclosure process prior to any public release.

---

**Affiliation Disclaimer:** This work is independent research by Jordan D. Endres and is not affiliated with, endorsed by, sponsored by, or officially connected to Google LLC, Google DeepMind, Alphabet Inc., or Springer Nature / Nature Portfolio. Preprints are self-published independent technical reports; any references to Gemini or Google products denote third-party tools used or evaluated, and all trademarks belong to their respective owners.
