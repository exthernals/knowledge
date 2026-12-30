# Assessment standard

## Purpose and scope

Validate specified objectives and competencies at lesson, module, level, curriculum or cross-domain learning path scope.

Related decisions — [KD-003](../decisions/KD-003.md), [KD-004](../decisions/KD-004.md), [KD-006](../decisions/KD-006.md), [KD-010](../decisions/KD-010.md), [KD-011](../decisions/KD-011.md), [KD-012](../decisions/KD-012.md), [KD-017](../decisions/KD-017.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

An assessment definition specifies the task and criteria. An attempt is an individual performance. Evidence is the work or observation used to judge it. The result records the judgment. Competency recognition evaluates evidence against a capability. Curriculum completion applies the curriculum’s full set of requirements.

## Requirements

Each assessment definition MUST specify a stable identity, scope, assessed objectives and competencies, method, instructions, permitted resources and assistance, expected evidence, evaluation criteria, required performance, applicable critical criteria, passing conditions and reassessment guidance.

- Select conceptual questioning, written explanation, practical demonstration, troubleshooting, scenario analysis, design evaluation, projects or integration exercises according to the outcome. Shared assessments MUST identify which criteria cover each objective.
- Distinguish formative feedback for improvement from summative validation against declared requirements. State which results count toward completion.
- Use rubrics, explicit criteria or numerical scoring. Describe how judgments combine. For scores normalized to 100 points, authors MAY use 80 as a recommended default passing threshold. Other justified thresholds and non-numeric criteria are valid.
- Evaluate mandatory critical criteria independently of the aggregate score. An assessment MUST NOT pass if any mandatory critical criterion fails or remains unverified. A score alone establishes no proficiency level.
- Specify reassessment for failed requirements, insufficient evidence, significant knowledge changes or relevant freshness needs. Explain the affected scope and reason. Avoid universal expiration periods.
- Keep individual attempts, evidence and results private. AI-assisted judgments require appropriate human oversight and MUST NOT be presented as equivalent to accredited professional examination results.

## Recommended practice

Authors SHOULD test the criteria against borderline cases and explain how assistance affects the assessed independence.

## Illustrative example

An illustrative comparison task uses an 80-point threshold and requires a justified choice as a critical criterion. A score of 90 with no justification fails. An alternative non-numeric rubric could require both a supported choice and an explanation of the trade-off.

## Validation

Check coverage and permitted assistance. Evaluate a passing case, a below-threshold case and a high score with a failed critical criterion. Confirm the result is distinct from recognition and curriculum completion.

## Limits and deferred work

Specific rubrics, scoring formulas, individual results and storage formats belong to later work.

## Related standards

[competency](competency.md), [curriculum](curriculum.md), [learning path](learning-path.md), [versioning](versioning.md), [accessibility](accessibility.md), [AI authoring](ai-authoring.md).
