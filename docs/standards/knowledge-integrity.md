# Knowledge integrity standard

## Purpose and scope

Evaluate evidence for substantive educational claims and document the scope of content review. Apply this standard to original, curated and hybrid learning material.

Related decisions — [KD-003](../decisions/KD-003.md), [KD-011](../decisions/KD-011.md), [KD-013](../decisions/KD-013.md), [KD-014](../decisions/KD-014.md), [KD-016](../decisions/KD-016.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

A claim is an assertion a reader may rely on. Evidence supports it within stated conditions. Verification records the checks performed on a particular revision.

## Requirements

Identify established facts, normative requirements, implementation behavior, empirical findings, recommended practices, engineering judgment, opinion and hypotheses. Substantive claims MUST have relevant, traceable support. Explain the basis of recommendations and distinguish judgment from observed behavior.

Suitable sources include technical standards, official specifications and documentation, primary source code and release documentation, academic research, peer-reviewed publications, textbooks, industry publications, reproducible experiments and credible independent or community sources. Evaluate each against the claim and context. Source categories carry no absolute ranking.

### Source validation

| Criterion | Review question |
| --- | --- |
| SV-001 — Authority | Who is responsible for the claim and what expertise or authority applies? |
| SV-002 — Relevance | Does the cited passage support this exact assertion? |
| SV-003 — Accuracy | Do the details agree with the available evidence? |
| SV-004 — Currency | Does the revision apply to the stated conditions? |
| SV-005 — Traceability | Can a reader locate the source and supporting passage? |
| SV-006 — Reproducibility | Can the observation or reasoning be checked? |
| SV-007 — Independence | Are sources independent or repeating one account? |
| SV-008 — Licensing | What rights apply to the proposed use? |
| SV-009 — Corroboration | What other evidence supports or challenges the claim? |
| SV-010 — Context | Which assumptions, versions and environments limit the conclusion? |

Authors MUST report disagreements, unavailable authoritative sources and unresolved uncertainty. Never fabricate citations, experiments, source access or verification. AI output requires independent evidence.

### Content quality states

| State | Meaning |
| --- | --- |
| `draft` | Material is in preparation. |
| `under_review` | Review is in progress. |
| `verified` | Actual review supports the material within a documented scope. |
| `needs_review` | A change, error or evidence gap calls for renewed review. |
| `deprecated` | Material is discouraged for new use. Explain why and identify any replacement. |

A `verified` claim MUST identify the reviewed material, scope and actual checks. Records SHOULD include date, method, relevant source revisions and unresolved limitations. Publication and URL availability alone establish no verification. Verification is bounded and fallible.

## Recommended practice

Critical scientific, security or other consequential claims SHOULD receive proportionately rigorous checks, including independent corroboration or reproducible tests where feasible.

## Illustrative example

Two hypothetical sources describe different behavior for different releases. State the version each covers. If the target release remains uncertain, flag the claim for review and describe the missing evidence.

## Validation

Match claims to source passages, review scope and limitations. Check that the stated quality status reflects actual review and that evidence remains applicable to the current revision.

## Limits and deferred work

Review records can be maintained manually. The [reference starter](../../templates/reference/reference.yaml) records the scope and method of source checks. Formal review schemas and automation are deferred.

## Related standards

[citation](citation.md), [governance](governance.md), [AI authoring](ai-authoring.md), [licensing](licensing.md), [versioning](versioning.md).
