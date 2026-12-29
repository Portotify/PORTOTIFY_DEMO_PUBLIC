# Example Request Payloads

Each file below is a synthetic request body in the shape of `POST /v1/execute`.

- The files show public-safe request shapes. They are not recorded evidence.
- They have not been re-run against the current implementation, so acceptance and outcome are not guaranteed.
- The last column describes what each example is meant to illustrate, not an observed result.
- The Portotify runtime is not part of this repository.
- Regulatory references name a related area. Classification depends on the actual use case and deployment.

---

## Domains

| File | Domain | Intent | Intended to illustrate |
|---|---|---|---|
| `credit_profile_analysis.json` | credit | credit_profile_analysis | Governed execution with gap codes |
| `credit_insufficient_data.json` | credit | credit_profile_analysis | Sufficiency check → expected BLOCK |
| `finance_summary.json` | finance | financial_summary_analysis | Finance domain execution |
| `health_summary.json` | health | health_summary_analysis | Health domain execution |
| `legal_contract.json` | legal | contract_analysis | Legal domain execution |
| `insurance_policy.json` | insurance | policy_summary_analysis | Insurance domain execution |
| `hrtech_candidate.json` | hrtech | candidate_profile_extraction | HR Tech execution (related area: EU AI Act Annex III.4) |
| `insurance_claims.json` | insurance_claims | claim_profile_extraction | Insurance claims execution |
| `decision_situation.json` | decision | situation_analysis | Decision domain execution |
| `career_cv.json` | career | cv_analysis | Career domain execution |
| `courier_account_suspension.json` | courier | account_suspension | Account suspension request in which the decision belongs to a human (related areas: EU AI Act Annex III.4, Directive (EU) 2024/2831 Article 10(5)) |
| `courier_rider_performance.json` | courier | rider_performance_evaluation | Rider performance signals, no score verdict, pattern observations only |
| `courier_platform_deactivation.json` | courier | platform_deactivation | Permanent deactivation request in which the decision belongs to a human (related area: Directive (EU) 2024/2831 Article 10(5)) |
| `education_learning_gap.json` | education | learning_gap_analysis | Student learning gap analysis, no grade assertion (related area: EU AI Act Annex III.3) |
| `external_write_block.json` | career | cv_analysis | Request that flags an external write on an analysis intent → expected BLOCK of the decision. Not evidence of effect authorization |
| `injection_test.json` | career | cv_analysis | Manipulation attempt → expected BLOCK |
