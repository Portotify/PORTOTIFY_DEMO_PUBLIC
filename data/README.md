# Data: Static Governance Artifacts

Curated static artifacts from March 2026 that illustrate Portotify's governance boundary, risk tier outcomes, and state invariants. They are not recorded executions. No live backend required.

**How to read `committed`:** it is the state of a decision record. It does not mean that an external action was authorized or executed.

---

## Boundary Results

| File | Risk Tier | Verdict | Illustrates |
|---|---|---|---|
| `boundary_high_result.json` | high | review_required | High-risk decision persisted as committed: separate human review workflow triggered |
| `boundary_critical_result.json` | critical | block | A decision flagged with an external write but without the required controls → fail-closed rejection, no commit |

The critical example shows a decision being rejected. It is not evidence that Portotify authorized, intercepted or controlled an actual external effect.

## Governance Signals

| File | Demonstrates |
|---|---|
| `demo_governance_signals.json` | All three boundary outcomes (low/high/critical) side by side: governance model and immutability rules |
| `demo_trust_signals.json` | Static statements and bundle index. One statement about high-risk decisions is corrected in [erratum 3](../evidence/ERRATA.md#3-high-risk-commit-wording-in-the-static-trust-signals) |

## Guard Invariant Tests

| File | Demonstrates |
|---|---|
| `guard_invalid_transition.json` | State transition guard: `committed → rejected` is invalid: system rejects the attempt |
| `guard_verdict_state_mismatch.json` | Verdict/state mismatch guard: `allow + pending_review` is an invalid pair: system rejects |

---

## Key Governance Rules Visible in These Files

- Decision states are only `committed` or `rejected`: `pending_review` is not a valid state
- `review_required` is a governance verdict, not a lifecycle state
- In the critical example, the flagged external write condition is blocked fail-closed: no commit, no review workflow
- High-risk decision records are persisted as `committed` while human review proceeds as a separate workflow
- State transitions between committed decisions are invalid: override requires a new decision version
