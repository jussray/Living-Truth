# Living Truth

## Current source evidence — 2026-12-20

**Application-code commit audited:** `62f71e898601b47b0b47e2b57fefa490d1255862`. This README status addition is documentation-only. Exact-main CI and Governance workflows passed.

This repository proves the portable evidence/reconciliation contract and local tests. The interactive operator UI and persistent entities belong to the separately identified Base44 app. No live Base44 runtime, production integration, or current portfolio-wide evidence feed is established by these repository checks. Living Truth remains separate from Entitled.


Living Truth is the canonical evidence and reconciliation engine for distinguishing what is **verified**, **inferred**, **unknown**, **blocked**, or **superseded**.

It is not Entitled. Entitled is a separate product with its own repository and job.

## Core loop

```text
CLAIM -> EVIDENCE -> RECONCILE -> RECEIPT -> CONTINUITY -> NEXT GATE
```

### Non-negotiable boundaries

- Evidence does not grant action authority.
- World evidence cannot verify project/runtime truth.
- Source/CI proof cannot be promoted into deployment/runtime proof.
- A changed subject version invalidates inherited proof.
- Historical evidence is preserved as provenance and superseded, not rewritten as current.
- Receipts and continuity cookies are always non-authorizing.

## Base44 binding

Canonical Base44 app id: `6a94a7bfcbb4366d37894ffd`.

The Base44 app owns the interactive operator UI and persistent entities. This repository owns the portable truth contract, deterministic reconciliation behavior, tests, and source-controlled architecture.

## Run

```bash
npm test
```

No third-party runtime dependencies are required.
