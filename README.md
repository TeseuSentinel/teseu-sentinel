# Teseu Sentinel

**Teseu Sentinel** is an independent cryptographic attestation layer designed to act as an impartial judge over critical systems — never as their silent subordinate.

It binds code, policies and workflows to verifiable evidence, using Git as a merkle-style audit log, without hidden overrides or private backdoors.

> If it cannot be independently verified, it is not trusted.  
> If it can be silently bypassed, it is not Teseu Sentinel.

---

## What Teseu Sentinel Does

- Provides **context-bound attestations**:
  - repository, branch, commit
  - file/path and policy reference
  - workflow / run metadata
  - decision (`allow` / `deny`)
  - timestamp and schema version

- Uses **Git as an audit ledger**:
  - attestations and decisions are recorded in an immutable, inspectable history
  - no external database is required for the MVP

- Enforces **no “God mode” semantics**:
  - no secret override API
  - any rule change, key change or policy change must leave a cryptographically verifiable trace

- Stays **external and plug-in friendly**:
  - integrates via adapters and CI/CD
  - does not depend on being embedded inside legacy systems it evaluates

---

## Repository Scope

This repository is the **canonical source** for:

- The `teseu_sentinel` Rust library (core attestation primitives).
- The reference CLI (`teseu-guardian`) for generating and verifying attestations.
- Official documentation:
  - specification
  - architecture notes
  - threat model
  - security guidelines

If an artifact is not verifiably derived from this repository, it MUST NOT be treated as an official Teseu Sentinel component.

---

## Status

**MVP / Early Stage**

- Reference implementation of contextual attestations.
- Initial Git-backed audit flow.
- Threat model and APIs under review.

Not recommended for blind production adoption yet:
- pin versions,
- review configuration,
- integrate with proper key management (HSM/KMS/KMS-like),
- and follow the upcoming SECURITY and SPEC docs.

---

## Governance

Teseu Sentinel is maintained by **Oztech Research Lab (Oztech)**.

The design goal is structural impartiality:
- no single operator (including maintainers) can silently bypass guarantees
- trust is anchored in public verification, not in individual identities

---

## Contact

For security reports, integration questions or formal review:

- `contato@oztech.com.br`
- (A dedicated security contact and key fingerprints will be published as the project matures.)

