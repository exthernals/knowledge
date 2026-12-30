# Governance standard

## Purpose and scope

Set proportionate review and publication procedures for official EKE work. Use this standard for submissions, corrections, disputes, deprecation and release decisions.

Related decisions — [KD-001](../decisions/KD-001.md), [KD-002](../decisions/KD-002.md), [KD-011](../decisions/KD-011.md), [KD-012](../decisions/KD-012.md), [KD-013](../decisions/KD-013.md), [KD-014](../decisions/KD-014.md), [KD-015](../decisions/KD-015.md), [KD-016](../decisions/KD-016.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

A role describes responsibility. One person MAY perform several roles. Review checks a change. Release readiness records the outcome of those checks. Publication requires separate authorization.

## Requirements

| Role | Responsibility |
| --- | --- |
| Ecosystem maintainer | Coordinate standards, catalog responsibilities and architecture decisions. |
| Domain maintainer | Maintain canonical knowledge, curriculum quality and domain dependencies. |
| Learning path maintainer | Check composition, progression and integration assessments. |
| Contributor | Explain the change, provide evidence, clear rights and declare consent. |
| Reviewer | Check the relevant requirements and record findings and limitations. |
| Learner | Report problems and control disclosure of personal work. |
| AI implementation agent | Inspect relevant decisions and standards, respect authorization and report actual checks. |

### Submission and review

1. Follow the [contribution guide](../../CONTRIBUTING.md) and obtain the [explicit declaration](../../CONTRIBUTING.md#contribution-declaration). Copyright assignment is unnecessary. Identify the affected material, rationale and checks.
2. Check ownership, licensing, third-party notices and privacy. Exclude restricted material. Before any authorized transfer, minimize and sanitize data, clear rights and confirm disclosure authority.
3. Match review depth to impact. Routine editorial changes need a focused accuracy check. Substantive changes require source and evidence review, curriculum and assessment alignment, accessibility, dependency and architecture checks as applicable. Escalate licensing and security-sensitive questions to appropriate reviewers. Handle sensitive details privately.
4. Use an ADR for material architectural changes. Record significant review findings, decisions and corrections in the change history. Keep content verification status and repository lifecycle independently visible.

### Corrections and release

- Record the affected passage, evidence and impact of a reported error. Flag uncertain material for review. Resolve disputes by comparing sources and scope with responsible maintainers. Document the resolution or unresolved limitation and notify affected maintainers.
- For deprecation, explain the reason, impact and replacement where available. Preserve historical references and review dependent material.
- Before declaring release readiness, check applicable review results, unresolved risks, references, rights, privacy and migration notes. Withhold material with unresolved blocking issues. Publication MUST have explicit authorization from the responsible owner.

These internal requirements add no downstream licensing restrictions.

## Recommended practice

Reviewers SHOULD keep a concise record proportional to the risk. Seek another reviewer where specialized judgment or conflicting interests warrant it.

## Illustrative example

A spelling correction needs a focused review. Changing a required demonstration calls for checks of objectives, evidence, competency impact and dependent paths. Record the reason and any reassessment implications.

## Validation

Inspect consent, review scope and disposition. Verify that issues have recorded outcomes, statuses are distinct and publication authority is explicit before release.

## Limits and deferred work

Roles imply no appointments or legal entity status. Automated enforcement, branch protection and CI/CD are outside this standard.

## Related standards

[repository](repository.md), [knowledge integrity](knowledge-integrity.md), [citation](citation.md), [assessment](assessment.md), [versioning](versioning.md), [AI authoring](ai-authoring.md), [licensing](licensing.md).
