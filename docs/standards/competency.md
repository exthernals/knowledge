# Competency standard

## Purpose and scope

Define observable capabilities and determine when evidence can satisfy a learning requirement.

Related decisions — [KD-003](../decisions/KD-003.md), [KD-004](../decisions/KD-004.md), [KD-006](../decisions/KD-006.md), [KD-009](../decisions/KD-009.md), [KD-010](../decisions/KD-010.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

A competency is a demonstrable capability in an explicit scope and context. An objective states the intended learning outcome. Proficiency describes demonstrated performance. Requirement resolution compares evidence with a particular requirement.

## Requirements

Each definition MUST provide a stable identity, title, description, canonical owner, scope and context, relevant learning outcomes, observable performance expectations, assessment coverage, evidence expectations and relevant prerequisite relationships.

### Proficiency

| Level | Name | Demonstrated performance |
| --- | --- | --- |
| 0 | Not Demonstrated | An assessment does not establish the specified capability. |
| 1 | Awareness | Recognizes relevant concepts and terminology. |
| 2 | Understanding | Explains concepts, principles and rationale. |
| 3 | Guided Application | Performs relevant tasks with guidance. |
| 4 | Independent Application | Independently applies knowledge and resolves relevant problems. |
| 5 | Advanced Application | Evaluates alternatives, designs solutions and optimizes within the assessed scope. |

Unassessed learners MUST have no numeric proficiency. Level 0 requires an assessment. Difficulty and proficiency are independent. Level 5 establishes no general professional expertise. Assign levels from observed performance and assistance, without converting scores directly into proficiency.

### Portability and prior learning

Apply [CE-001–006](../decisions/KD-003.md#competency-reuse-eligibility) before recognizing a competency elsewhere.

1. Confirm matching identity or explicit equivalence.
2. Compare proficiency and demonstrated independence with the requirement.
3. Check evidence quality, relevance and assessment coverage.
4. Compare scope and context.
5. Review revision compatibility.
6. Confirm that no mandatory reassessment remains.

Consider education, projects, research, professional experience and external assessments. Unsupported self-report alone MUST NOT establish recognition.

### Requirement resolution

| Outcome | Use |
| --- | --- |
| `satisfied` | All applicable checks pass. |
| `partial` | Verified evidence covers part of the requirement. Identify the gap. |
| `unsatisfied` | Evaluation establishes that the requirement is unmet, with no qualifying coverage. |
| `reassessment_required` | A mandatory reassessment is outstanding. |
| `unverified` | Available information cannot establish the outcome. |

Only `satisfied` clears a mandatory requirement. If reassessment is mandatory, use `reassessment_required` even when earlier evidence covers part of the requirement. Record the basis for the outcome independently of lesson completion and assessment attempt status.

## Recommended practice

Reviewers SHOULD explain which evidence supports each capability and what further demonstration would close a gap.

## Illustrative example

An assessed learner compares estimates with prompts at level 3. A requirement for independent comparison at level 4 remains `partial` if the evidence covers the task but lacks independence. A learner with only an unsupported claim remains unassessed and the requirement is `unverified`.

## Validation

Check identity, scope, independence, evidence and revision before accepting portability. Verify that an unassessed case has no numeric default and that recognition leaves historical completion intact.

## Limits and deferred work

Learner-state schemas, actual equivalence mappings and resolution software are deferred.

## Related standards

[assessment](assessment.md), [curriculum](curriculum.md), [learning path](learning-path.md), [identification](identification.md), [versioning](versioning.md).
