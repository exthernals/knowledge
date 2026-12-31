# Certification alignment standard

## Purpose and scope

Align relevant curricula and learning paths with public professional objectives while keeping certification and paid training optional.

Related decisions — [KD-004](../decisions/KD-004.md), [KD-010](../decisions/KD-010.md), [KD-016](../decisions/KD-016.md), [KD-017](../decisions/KD-017.md), [KD-018](../decisions/KD-018.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

A blueprint describes the provider’s published objectives. A mapping connects an EKE competency to an objective. Coverage describes curriculum scope. Learner proficiency, examination readiness, examination success, eligibility and certification acquisition require separate evidence.

## Requirements

Each relevant certification definition SHOULD document stable identity, official name, issuer, relevant domains, provider level or classification where available, public objective references, blueprint revision or publication date, verification date, eligibility and experience requirements, verified examination format, relevant renewal requirements and official links. Include competency mappings, assessment coverage and known gaps. Unknown metadata MUST remain unknown.

- Use official public objectives. Where the blueprint lacks a version, record the available date and a verified source snapshot or equivalent traceable reference. Identify unavailable details.
- Map competencies to individual objectives or sufficiently granular published objective groups. Identify the curriculum revision, assessment coverage and gaps. Reuse equivalent learning outcomes across providers.
- Any coverage calculation MUST disclose objective scope, denominator, mapping revision and methodology, including treatment of partial coverage. Avoid percentages without supporting evidence.
- Use independent exercises and practice assessments. Do not reproduce proprietary blueprints, courseware or exam content without rights. Exam dumps and confidential questions are prohibited.
- Completion MUST remain independent of paid certification acquisition. Avoid unsupported claims of affiliation, accreditation, examination success or professional readiness.

### Mapping status

| Status | Meaning |
| --- | --- |
| `not_mapped` | No mapping exists. |
| `planned` | Coverage is intended but material is unavailable. |
| `partially_covered` | Some objective requirements have corresponding material. Record the gaps. |
| `covered` | The mapped curriculum addresses the full objective scope. |
| `validated` | Review confirms full coverage and assessment alignment against the identified blueprint revision. Record the review basis. |

A mapping MUST NOT serve as proof of learner proficiency.

## Recommended practice

Maintainers SHOULD revisit mappings when a provider changes its objectives or a curriculum changes assessment coverage.

## Illustrative example

A hypothetical objective asks learners to compare alternatives and explain a trade-off. A lesson addressing comparison alone is `partially_covered`. Document the missing explanation rather than counting the objective as fully covered.

## Validation

Check the official revision, objective granularity, competency references, assessment coverage, gaps and calculation method. Verify that no mapping implies a learner result or mandatory exam.

## Limits and deferred work

Use the [certification registry guide](../../registry/README.md#certifications) and [mapping starter](../../templates/certification/certification.yaml). Provider selection, production entries and formal mapping schemas are deferred.

## Related standards

[identification](identification.md), [competency](competency.md), [assessment](assessment.md), [citation](citation.md), [knowledge integrity](knowledge-integrity.md), [accessibility](accessibility.md).
