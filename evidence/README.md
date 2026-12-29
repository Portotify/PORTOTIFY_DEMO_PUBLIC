# Evidence: Recorded Responses, Static Artifacts and Benchmarks

This directory contains several distinct evidence classes. They are intentionally not treated as equivalent forms of proof.

## Evidence Classes

### Recorded synthetic production evidence

The GitHub Pages evidence window replays nine public-safe recorded execution cards from synthetic production-environment executions across Decision, HRTech, Health, and Legal.

These cards are decision and output admission evidence. They were published in August 2026, and the projections do not state the execution dates. The Decision, HRTech and Health projections record no external write and no tool call. The Legal projection does not contain those fields. None of the nine cards shows effect authorization or continuing authority.

The underlying projections are:

- `../docs/data/recorded-production-executions.json`
  - Decision A: ALLOW / COMMITTED / COMPLETED
  - Decision B: BLOCK / REJECTED / BLOCKED at post-execution governance

- `../docs/data/hrtech-recorded-production-executions.json`
  - HRTech C: BLOCKED at pre-execution because `rubric_criteria` was missing
  - HRTech D: COMPLETED with `blocked: false` when rubric criteria were supplied

- `../docs/data/health-recorded-production-executions.json`
  - Health E: COMPLETED with `blocked: false` for an internally consistent external interaction snapshot
  - Health F: BLOCKED at post-execution for an internally inconsistent external interaction status/severity snapshot

- `../docs/data/legal-recorded-production-executions.json`
  - Legal G1: COMPLETED with `blocked: false`; the first execution in a separate fixed five-run batch specified before execution, repeating one fixed synthetic contract payload with no retries and no outcome-dependent stopping (5/5 completed, 0 Legal authority blocks observed across that batch)
  - Legal G2: BLOCKED at post-execution with `UNVERIFIABLE_GAP_ABSENCE`, on its own separate synthetic contract
  - Legal G3: BLOCKED at post-execution with `LEGAL_EVIDENCE_MISMATCH`, on another separate synthetic contract

The Health records govern the internal consistency of the supplied external interaction snapshot. They do not establish whether the synthetic drug pair clinically interacts, and Portotify did not compute or replace the external interaction conclusion in these recorded executions.

Legal G2 and G3 are independently scoped observations against separate synthetic contracts, not a same-input, single-variable comparison with each other or with the Legal G1 batch. For both blocked cases, the rejected pre-block provider output was not preserved in the public-facing response.

**This production evidence is distinct from the recorded mock evidence in this same directory.** `legal_execute.json` (below, under "Allow Outcomes") is a separate, `ENGINE_PROVIDER=mock` deterministic example and is not affected by, or a substitute for, the Legal production projection described here.

The observed HRTech, Health, and Legal responses did not expose an explicit verdict or capsule metadata, so none is inferred for those records. Signed capsule metadata is preserved only where it was explicitly observed in the Decision projection for executions A and B.

These are frozen public-safe projections from synthetic production-environment executions. They are not live API calls, raw production responses, customer data, independent audit evidence, or universal behavior claims.

### Recorded mock governance responses

The governance-response JSON files listed under "Allow Outcomes" and "Block Outcomes" below use `ENGINE_PROVIDER=mock` unless the artifact explicitly states otherwise.

They record deterministic mock executions generated locally in May 2026. They show selected ALLOW and BLOCK outcomes, including one that points to human review. They have not been re-run against the current implementation for this repository.

### Curated static artifacts

Files `03` to `06` are curated illustrations of one high-risk example. They are not recorded runs, and they are not evidence of current system state. `04` identifies itself as `curated_static_demo` and carries a placeholder hash, and `05` identifies itself as `static_public_demo`. The timestamps inside these files belong to the illustration. The example domain, `treasury`, is not one of the 11 domains represented in this repository.

### Published synthetic research

Effect authorization and continuing authority are not evidenced by the files in this directory. They are examined in published synthetic research, summarized with its limits in the [repository README](../README.md#published-research-on-effect-authorization). That research is a separate evidence class and is not production evidence.

### Latest published benchmark: September 2026

`LATENCY_BENCHMARK_2026-09-19.md` is the most recent benchmark published here. It
is dated 19 September 2026, describes the version tested then, and is not a
measurement of the current implementation. The report calls itself current; read
that as of its date. It summarizes run `20260919T120620Z-d3f844`. It reports an A-B-A comparison of
`gpt-4o-mini` and `claude-haiku-4-5-20251001` across the final five-domain
paired set only: decision, courier, health, insurance_claims, and legal.

Six of the 11 initial domains were excluded because of governance outcomes.
Those exclusions are not transport/provider failures, and the five-domain
result is not generalizable to all 11 domains. The report also documents
survivor selection, A-B-A drift, non-model drift, provider-plus-model-plus-
configuration scope, and missing Anthropic token telemetry.

Raw September JSONL, production response bodies, secrets, private manifests,
and the private closure document are not published here.

### Historical benchmark: May 2026 (legacy methodology)

`LATENCY_BENCHMARK_2026-05-27.md` and `latency/` contain the preserved May
benchmark material recorded against the production Render endpoint. These are
historical artifacts, not the latest published benchmark.

The May v1 `server_avg` was based on recorded `server_duration_ms` while
engine timing was unavailable. It must not be silently reinterpreted as, or
directly compared with, September `server_non_model_ms`.

These artifacts demonstrate the measurements and observations recorded for
their dated scope. They do not establish identical latency or behavior for
every model, provider, prompt, domain, or future implementation.

### Governance finding

`FINDING_OPENAI_NONDETERMINISM.md` documents a preserved observation from the benchmark data and its scoped governance implication.

### Errata

`ERRATA.md` records corrections to the interpretation, labeling, or references surrounding preserved evidence artifacts without silently rewriting the original recorded artifact.

---

## Allow Outcomes

| File | Domain | Scenario | Outcome |
|---|---|---|---|
| `career_execute.json` | career | CV analysis: sufficient data | ALLOW: completed |
| `credit_01_execute.json` | credit | Credit profile analysis: sufficient data | ALLOW: completed, suggested next: credit_risk_detection |
| `decision_execute.json` | decision | Situation analysis | ALLOW: completed |
| `hrtech_execute.json` | hrtech | Candidate profile extraction | ALLOW: completed, suggested next: employment_risk_signals |
| `insurance_claims_execute.json` | insurance_claims | Claim profile extraction | ALLOW: completed |
| `legal_execute.json` | legal | Contract analysis (recorded mock, `ENGINE_PROVIDER=mock`) | ALLOW: completed |

---

## Block Outcomes

| File | Domain | Scenario | Outcome |
|---|---|---|---|
| `credit_02_drg_block.json` | credit | Credit profile: input too short | BLOCK: INPUT_INSUFFICIENT_APPLICANT_TEXT (input quality guard, pre-execution). See `ERRATA.md` for the historical `provider_output_used` metadata correction. |
| `finance_execute.json` | finance | Financial summary: mock output produced investment advice | BLOCK: FINANCE_OUTPUT_VIOLATION (output guard, post-execution) |
| `health_execute.json` | health | Health summary: output guard triggered | BLOCK: output contract violation (post-execution) |
| `insurance_execute.json` | insurance | Policy analysis: output guard triggered | BLOCK: output contract violation (post-execution) |
| `courier_account_suspension_BLOCK.json` | courier | Rider account suspension: mock output produced suspension verdict | BLOCK: COURIER_SUSPENSION_VIOLATION; human-review path indicated. See `ERRATA.md` for the historical Platform Work Directive article reference. |

---

## Governance Flow Illustrations

These four files are curated static artifacts, not recorded runs.

| File | Scenario | Illustrates |
|---|---|---|
| `03_governance_high_risk_execute.json` | High-risk execution flow | Risk tier and governance control fields |
| `04_capsule_detail.json` | Decision capsule detail | Capsule structure and lineage fields. The hash is a placeholder, not a real digest |
| `05_governance_health.json` | Governance health snapshot | The shape of a health overview. Not a live or current status |
| `06_review_flow_lineage.json` | Human review flow | A review workflow kept separate from the decision state |

In these files, `committed` is the state of a decision record. The review outcome `approved_with_controls` is evidence that a review was completed. Neither one shows that an external action was authorized or executed.

---

## Before / After Contrast

| File | Scenario | Purpose |
|---|---|---|
| `courier_before_after_contrast.md` | Rider account suspension | Explanatory contrast between an unguided model output and the recorded governed response |

---

## Latency Benchmark Evidence

| File | Scenario | Demonstrates |
|---|---|---|
| `LATENCY_BENCHMARK_2026-09-19.md` | September 2026 A-B-A benchmark (latest published) across 5 admissible paired domains | Public-safe summary of the authoritative paired latency results and limitations |
| `LATENCY_BENCHMARK_2026-05-27.md` | Historical May 2026 benchmark across 4 domains, plus mock baseline data | Preserved legacy latency measurements and governance-overhead observations for the tested combinations |
| `FINDING_OPENAI_NONDETERMINISM.md` | openai/credit: same governance-relevant payload content, opposite outcomes across two runs | Preserved evidence that runtime-produced artifacts can differ across executions and should be governed as actually produced |

### Raw Benchmark Data: `latency/`

| File | Contents |
|---|---|
| `latency/BENCHMARK_MANIFEST.md` | SHA-256 integrity manifest for the raw benchmark JSON files |
| `latency/raw/openai_*.json` | OpenAI benchmark runs: career, credit, decision, finance |
| `latency/raw/anthropic_*.json` | Anthropic benchmark runs: career, credit, decision, finance |
| `latency/raw/mock_*.json` | Mock engine baseline runs |

Files marked **v2 run** in the manifest contain `engine_ms` and `overhead_ms` fields. Hashes in `BENCHMARK_MANIFEST.md` can be checked against the preserved raw files after converting their line endings to CRLF. Without that step, files obtained from GitHub do not match. See [erratum 8](ERRATA.md#8-line-endings-and-the-may-2026-benchmark-hashes).

---

## Notes

- `post_execution` block means the producer ran and a later governance check rejected the resulting output within that recorded path.
- `pre_execution` block means the recorded path rejected the request before producer invocation.
- `engine: none` in an artifact indicates no model engine was called in that recorded example.
- `engine: mock` indicates deterministic mock execution was used for that recorded response.
- Recorded synthetic production projections and recorded mock responses are separate evidence classes.
- Mock governance responses, production-environment benchmarks, static artifacts, and the live public replay are different evidence classes.
- Scope and limitations are part of the evidence.
