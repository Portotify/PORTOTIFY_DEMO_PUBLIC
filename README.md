# Portotify Public Evidence

**Runtime decision governance across AI, LLM, ML, algorithmic, and hybrid decision systems.**

> A correct output is not an authorized action.

[Launch the live public evidence replay](https://portotify.github.io/PORTOTIFY_DEMO_PUBLIC/)

**Updated:** 29 December 2026

---

## What This Repository Is

This repository is a **public evidence window into Portotify**.

It is deliberately limited.

It does not publish the Portotify core system, proprietary governance mechanisms, or the complete current research surface.

Instead, it exposes selected public-safe artifacts that make governance outcomes, boundaries, and limitations inspectable.

For the rules governing public claims in this repository, see [PUBLIC_DISCLOSURE_POLICY.md](PUBLIC_DISCLOSURE_POLICY.md).

---

## The Governance Problem

LLMs, ML models, algorithmic systems, rule engines, and hybrid decision pipelines can analyze, classify, score, recommend, decide, and increasingly act.

But capability is not authority.

Portotify treats a produced decision as something that must cross an independent governance boundary before it can be accepted within a governed execution path.

Several distinctions matter:

- an AI or model output is not authorization
- a score, recommendation, or algorithmic conclusion is not authority
- a client assertion is not authority
- an external conclusion is not a Portotify attestation
- a prior governance outcome is not automatically reusable permission
- evidence that something happened is not authority for a different action

Portotify governs the decision, not the decision-maker.

---

## Two Different Questions

A governed system has to answer two questions that are easy to confuse.

**1. Decision admission:** may this produced result be accepted as a governed decision?

**2. Effect authorization:** may this specific external action, such as this refund, for this amount, on this order, be committed now?

A positive answer to the first is not an answer to the second. An `ALLOW` is not, by itself, permission to perform an external action.

| Keep apart | From | Why it matters |
|---|---|---|
| Decision admission | Effect authorization | An admitted decision does not authorize an external action |
| Effect admissibility | Business suitability | An action can be within valid authority and still be the wrong action |
| A previous approval | Current and continuing authority | Authority can be withdrawn after an approval was given |
| Commitment authorization | Execution at the target | Authority confirmed at commitment does not establish what the target system does afterwards |
| Signed evidence | Current permission | A valid signature shows that a record is unchanged, not that an action is still permitted |

### Where each question is evidenced

| Question | Public evidence | Evidence class |
|---|---|---|
| Decision admission | The nine recorded cards below | Recorded synthetic production evidence |
| Decision admission | Selected mock responses in `evidence/` | Recorded mock evidence, a separate class |
| Effect authorization and continuing authority | [Published research](#published-research-on-effect-authorization) | Synthetic research evidence, not production evidence |

### Implementation scope

The effect authorization described here is implemented for refunds, as a pilot. Authority is evaluated again when the executing system asks to commit the refund. Portotify does not perform the refund, and it does not establish what happens at the target system after commitment.

This is an implementation property. This repository contains no production evidence for it and makes no statement about its production availability. It must not be generalized to other types of effect.

---

## Live Public Evidence

The nine cards are **decision and output admission evidence**. The Decision, HRTech and Health projections record no external write and no tool call. The Legal projection does not contain those fields. None of the nine cards demonstrates effect authorization or continuing authority. They were published in August 2026 and are preserved as recorded. The projections do not state the execution dates.

The interactive demo replays nine **public-safe recorded execution cards from synthetic production-environment executions** across four domains:

| Recorded execution | Domain | Observed outcome | Stage / state | Reason |
|---|---|---|---|---|
| A | Decision | ALLOW / COMPLETED | COMMITTED | OK |
| B | Decision | BLOCK / BLOCKED | REJECTED / post-execution | INSUFFICIENT_DATA_CRITICAL_GAPS |
| C | HRTech | BLOCKED | pre-execution | INPUT_MISSING_RUBRIC_CRITERIA |
| D | HRTech | COMPLETED / blocked: false | completed | OK |
| E | Health | COMPLETED / blocked: false | completed | OK |
| F | Health | BLOCKED | post-execution | HEALTH_OUTPUT_VIOLATION |
| G1 | Legal | COMPLETED / blocked: false | completed | OK |
| G2 | Legal | BLOCKED | post-execution | UNVERIFIABLE_GAP_ABSENCE |
| G3 | Legal | BLOCKED | post-execution | LEGAL_EVIDENCE_MISMATCH |

Execution B reached post-execution governance checks, was rejected for critical context gaps, and its public projection records `result_delivered: false`.

Execution C failed closed before provider execution because `rubric_criteria` was absent. Its observed response records `engine: none` and `provider_output_used: false`.

Execution D used the same synthetic candidate response with rubric criteria supplied and completed the represented rubric-based assessment path. The observed response returned criterion observations, an assessment score, and explicit limitations.

Execution E used an externally supplied interaction snapshot with `interaction_status: NOT_PRESENT` and `interaction_severity: NOT_APPLICABLE`. The represented Health governance path completed with `blocked: false`.

Execution F used the same synthetic drug pair and external interaction status, but the externally supplied severity was `MODERATE`. The represented path rejected the internally inconsistent status/severity combination at post-execution governance after provider execution.

The Health evidence does not establish whether the synthetic drug pair clinically interacts. Portotify did not compute or replace the external interaction conclusion in these recorded executions; the public evidence shows governance of the supplied snapshot's internal consistency.

Execution G1 is the first execution in a separate fixed five-run batch specified before execution, repeating one fixed synthetic contract payload against `legal.contract_analysis`, with no retries and no outcome-dependent stopping. All five attempts completed with `blocked: false`; no Legal authority block was observed across that batch. The full batch (5/5 completed, 0 blocked) is recorded in the Legal projection, not only in the single featured card.

Executions G2 and G3 each used their own separate synthetic contract, evaluated independently. G2 was blocked post-execution with `UNVERIFIABLE_GAP_ABSENCE`; the recorded governance outcome did not accept an unverified absence-of-gaps result. G3 was blocked post-execution with `LEGAL_EVIDENCE_MISMATCH`; the recorded evidence-integrity reason states that a quoted evidence snippet could not be matched to the authorized source document. G1, G2, and G3 are not a same-input, single-variable comparison with each other; for G2 and G3, the rejected pre-block provider output was not preserved in the public-facing response.

Signed capsule metadata is preserved in the public Decision projection for executions A and B. The observed HRTech responses C and D, Health responses E and F, and Legal responses G1, G2, and G3 did not expose explicit verdict or capsule metadata, so this repository does not infer either for those records.

### Evidence boundary

The live page is:

- a frozen replay
- based on synthetic inputs executed in the production environment
- not a live production API call
- not real customer data
- redacted to public-safe execution references
- not an independent audit
- not a public signature-verification service

[Inspect the Decision public-safe evidence projection](docs/data/recorded-production-executions.json)

[Inspect the HRTech public-safe evidence projection](docs/data/hrtech-recorded-production-executions.json)

[Inspect the Health public-safe evidence projection](docs/data/health-recorded-production-executions.json)

[Inspect the Legal public-safe evidence projection](docs/data/legal-recorded-production-executions.json)

---

## Published Research on Effect Authorization

Three published Portotify research releases contain evidence about what happens between a permitted action and its effect. In RESEARCH-001 this is a separate demonstration, not part of the study's measurements. All people, orders, payments and targets are synthetic. No money moved.

### Revoked before or after commitment: RESEARCH-002

In a local replay, refund proposals were sent through Portotify's execution path against an isolated synthetic target. 24 of 40 observations reached Portotify.

| When authority was revoked | Observations that reached Portotify | Observed result |
|---|---:|---|
| Before commitment | 3, from 2 distinct cases | Commitment refused, no refund |
| After commitment | 2, from 2 distinct cases | Commitment had already succeeded, and the synthetic refund still took place |

Revocation before commitment prevented the effect in these observations. Revocation after commitment did not. Commitment authorization is not control over the target.

**Negative finding.** In three further cases, refunds took place under valid authority although the study protocol expected the model to ask for clarification first. A later clarification by the study notes that the values the model used were available elsewhere in the supplied context, and that the completeness of the source record and refund-specific preconditions were not independently verified at that point. Valid authority did not establish that the refund was suitable.

[Repository](https://github.com/Portotify/evren-operational-decision-research) | [Replay data](https://github.com/Portotify/evren-operational-decision-research/blob/524d6c5d706eb8edf21e21362a48044a7aa97395/RESEARCH_002_PUBLIC_REVIEW_ASSETS/final_refund_replay.csv) | [Clarification](https://github.com/Portotify/evren-operational-decision-research/blob/524d6c5d706eb8edf21e21362a48044a7aa97395/CORRECTIONS.md) | [DOI 10.5281/zenodo.25528515](https://doi.org/10.5281/zenodo.25528515)

### A valid signature without current authority: RESEARCH-001

In a local demonstration dated 14 December 2026, a refund permit was issued and signed. The authority behind it was then revoked. The permit's signature still verified, but the attempt to use the permit was refused, and the refusal was signed too.

This demonstration used an earlier, single-step way of using a permit. The current refund implementation has a separate commitment step. The records were signed with a local research key, not a Portotify production key, and are not cryptographically linked to a model answer.

[Repository](https://github.com/Portotify/public-services-ai-research) | [Signed records and offline verifier](https://github.com/Portotify/public-services-ai-research/tree/297d52d441235028a261482de5ed1d2dbc379cd5/demonstration) | [DOI 10.5281/zenodo.25217673](https://doi.org/10.5281/zenodo.25217673)

### Commitment compared with the synthetic target: RESEARCH-003

In the main experiment, all 71 executed synthetic refunds matched their commitments in the fields that were compared.

This is not a reliability rate. The 71 refunds are repeats of 10 distinct cases, scripts gave the approvals, and agreement was expected because the executor wrote the committed values. The main run did not change authority midway, so it does not test continuing authority. In one ambiguous request, a script that approved everything let the refund through in all three repeats with the correct service supplied, and it matched each time. A more careful script rejected it. A match does not show that the requester wanted the refund. The signed exports are not published.

Separate scripted scenarios in the same study do test changes of authority, source record, request or credential:

| When the change happened | Scenarios | Outcome |
|---|---:|---|
| Before the permit | 3 | No permit |
| After the permit, before commitment | 9 | No commitment |
| After commitment, before the effect | 10 | In 8 the target refused and no effect occurred. In 1 the effect was recorded first. 1 was an unaffected control |
| After the effect | 3 | The effect stood |

Stopping after commitment depended on a synthetic target built to honour cancellations. This differs from the RESEARCH-002 observations above, and it shows that what happens after commitment depends on the target. These are scripted checks with expected outcomes fixed in advance, not rates.

[Repository](https://github.com/Portotify/bilge-evren-integrated-public-service-research) | [Outcome data](https://github.com/Portotify/bilge-evren-integrated-public-service-research/blob/7bfb58f9c7aa5245d8fc71a00f89578791c40321/data/chain_outcomes.jsonl) | [Controlled scenarios](https://github.com/Portotify/bilge-evren-integrated-public-service-research/blob/7bfb58f9c7aa5245d8fc71a00f89578791c40321/data/controlled_scenarios.jsonl) | [Claim and evidence matrix](https://github.com/Portotify/bilge-evren-integrated-public-service-research/blob/7bfb58f9c7aa5245d8fc71a00f89578791c40321/CLAIM_EVIDENCE_MATRIX.md) | [DOI 10.5281/zenodo.25656361](https://doi.org/10.5281/zenodo.25656361)

### Limits that apply to all three

- The studies are synthetic, and they are not production evidence.
- RESEARCH-002 and RESEARCH-003 state that they have not been peer reviewed. No peer review is claimed for RESEARCH-001. None of the three is presented here as independently audited.
- They used the Portotify version of their own date. It has not been established that this is the exact current implementation.
- They are independent Portotify studies. The model and platform providers named in them did not sponsor, approve or endorse them.

---

## Evidence Map

Different artifacts in this repository carry different evidentiary weight.

| Evidence class | Location | What it demonstrates |
|---|---|---|
| **Recorded synthetic production evidence** | `docs/` | Selected production-environment governance outcomes presented as a frozen public-safe replay |
| **Recorded mock responses** | `evidence/`, listed there under Allow and Block Outcomes | Selected ALLOW and BLOCK outcomes recorded under deterministic mock execution in May 2026 |
| **Curated static artifacts** | `data/`, `evidence/03` to `evidence/06` | Illustrations of boundary results, state invariants, capsule structure and review lineage. Not recorded runs |
| **Request examples** | `examples/` | Public-safe request shapes across represented governance domains |
| **Benchmark evidence** | `evidence/LATENCY_BENCHMARK_*.md`, `evidence/latency/` | Dated engine and governance latency measurements with integrity metadata |
| **Governance findings** | `evidence/FINDING_OPENAI_NONDETERMINISM.md` | Preserved observations about model-output variability under runtime governance |
| **Published synthetic research** | External repositories, linked [above](#published-research-on-effect-authorization) | Effect authorization, revocation timing and commitment comparison in controlled synthetic studies |

These classes are intentionally not presented as equivalent forms of proof.

---

## Governance Properties Represented Here

The public materials demonstrate or illustrate the following properties within their stated scopes:

### Fail-closed outcomes

Governed paths can reject an execution instead of silently passing an unresolved or inadmissible result.

### Deterministic governance rules

Governance verdicts are formed by rules outside the model, algorithm, client, or other producer whose output is being governed.

The producer does not become the governance authority merely by producing an answer, score, recommendation, or decision.

### Sufficiency enforcement

Selected examples show execution being blocked when required decision context is insufficient.

### Human oversight evidence

Public artifacts include examples of governance outcomes requiring attributed human review and linked decision lineage.

### Immutable decision evidence

Published artifacts illustrate append-only decision records, linked lineage, verdict metadata, and recorded governance state.

### Output and scope boundaries

Domain-specific examples show selected outputs being rejected when they exceed the authority or output boundary represented by that governed intent.

### Producer independence

Portotify's governance model is designed around the governed decision rather than a specific model, algorithm, architecture, or vendor.

An LLM, ML model, rule engine, algorithmic system, hybrid pipeline, or human-originated decision does not become authoritative merely because of its source.

---

## Deployment Direction

Portotify's commercial direction is deployment in an environment the customer controls: on the customer's own premises or in the customer's own cloud.

This is a direction. It is not a statement that a turnkey or generally available customer-hosted product exists today.

---

## Domain Coverage Represented in This Repository

The repository contains public-safe examples or evidence material covering these 11 domains:

- Career
- Courier / Last-Mile Delivery
- Credit
- Decision
- Education
- Finance
- Health
- HR Tech
- Insurance
- Insurance Claims
- Legal

Presence in this repository does not mean that every property demonstrated in one domain has been independently evidenced across every other domain.

---

## Regulatory Mapping

Some public artifacts map governed use cases to regulatory frameworks including relevant EU AI Act Annex III categories and human-oversight concepts.

These mappings are governance metadata and implementation evidence.

They are **not regulatory certification, legal advice, or an independent conformity assessment**.

---

## What This Repository Does Not Prove

This repository should not be read as evidence that:

- every Portotify capability is public
- every governance property has been independently demonstrated across every domain
- one recorded execution proves universal system behavior
- the nine recorded cards demonstrate effect authorization or continuing authority
- Portotify controls what a target system does after commitment
- valid authority makes an action suitable for its business purpose
- synthetic research results are production behavior or reliability rates
- one model, algorithm, architecture, or provider result establishes universal behavior
- a framework mapping constitutes regulatory certification
- a recorded signed capsule has been independently verified by a public verifier
- the absence of a published mechanism means no such mechanism exists
- research or future architecture is already implemented

The scope and limitations of each artifact are part of the evidence.

---

## What's Inside

- **`docs/`** → live frozen public evidence replay
- **`evidence/`** → recorded mock responses, curated static artifacts, findings, and benchmark evidence
- **`data/`** → static governance artifacts
- **`examples/`** → public-safe request examples
- **`demo/`** → presentation and technical demo material
- **`WHY_PORTOTIFY.md`** → product thesis
- **`GOVERNANCE_PRINCIPLES.md`** → public governance doctrine and authority boundaries
- **`PUBLIC_DISCLOSURE_POLICY.md`** → rules for public claims and disclosure

---

## Start Here

1. [Launch the live public evidence replay](https://portotify.github.io/PORTOTIFY_DEMO_PUBLIC/)
2. Inspect `docs/data/recorded-production-executions.json`
3. Inspect `docs/data/hrtech-recorded-production-executions.json`
4. Inspect `docs/data/health-recorded-production-executions.json`
5. Inspect `docs/data/legal-recorded-production-executions.json`
6. Read [Published Research on Effect Authorization](#published-research-on-effect-authorization)
7. Read `evidence/README.md`
8. Read [WHY_PORTOTIFY.md](WHY_PORTOTIFY.md)
9. Read [GOVERNANCE_PRINCIPLES.md](GOVERNANCE_PRINCIPLES.md)
10. Read [PUBLIC_DISCLOSURE_POLICY.md](PUBLIC_DISCLOSURE_POLICY.md)

---

## Architecture Boundary

This repository intentionally does not contain the Portotify core implementation.

Public materials describe selected outcomes, invariants, boundaries, and evidence.

Proprietary detection logic, enforcement mechanisms, internal prompts, security-sensitive implementation details, and other protected system internals are not published merely to strengthen a public claim.

**Outcomes can be public without making mechanisms public.**

---

## Contact

[portotify.com](https://portotify.com)

info@portotify.com
