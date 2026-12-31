# Learning path standard

## Purpose and scope

Compose existing learning units around competency outcomes within or across domains. Apply this standard to shared path definitions.

Related decisions — [KD-003](../decisions/KD-003.md), [KD-004](../decisions/KD-004.md), [KD-005](../decisions/KD-005.md), [KD-006](../decisions/KD-006.md), [KD-010](../decisions/KD-010.md), [KD-012](../decisions/KD-012.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

A public learning path describes a route to outcomes. An individual learning plan selects and schedules work for a learner. A specialization narrows the target to a particular practice area. A personal learning session records actual work.

## Requirements

Each path MUST provide the following information.

- Stable identity, purpose, scope, target audience and entry requirements.
- Target competencies, minimum proficiency for each and explicit prerequisites.
- Required components, elective choices and selection rules, recommended progression and milestones.
- Integration activities, appropriate assessments, capstone where warranted and exit requirements.
- Estimated effort with assumptions and applicable certification alignment.

Reference canonical units and their applicable revisions. Authors MUST NOT reproduce entire domain curricula. Contextual extensions and integrated material MAY teach distinct objectives. Assess new integrated capabilities. A path MUST exclude personal schedules, progress and private records.

### Relationships

| Relationship | Effect |
| --- | --- |
| `requires` | Mandatory prerequisite. Progress depends on satisfaction. |
| `recommends` | Suggested preparation. |
| `extends` | Adds a contextual objective to a foundation. |
| `integrates` | Combines units for a shared outcome. |
| `related_to` | Offers a connection for exploration. |

Only `requires` blocks automatically. Declare any accompanying prerequisite separately. Required components define what counts toward exit. Their sequence is mandatory only where prerequisites establish it.

Paths MAY compose other paths when the mandatory dependency chain stays acyclic. Domains MUST NOT require paths. Apply competency recognition to shared requirements and count shared effort once unless repetition or reassessment is justified.

## Recommended practice

Authors SHOULD explain where a learner can enter with prior evidence and where a specialization adds new work.

## Illustrative example

Two elective routes reuse a comparison lesson. A learner with compatible evidence can satisfy the shared prerequisite. A new integration task still asks the learner to justify a choice under competing constraints.

## Validation

Trace each exit requirement to a competency, minimum proficiency and assessment. Check all elective routes for feasibility, cycles, duplicated effort and mandatory integration work. Confirm the path contains no personal state.

## Limits and deferred work

Use the [path starter](../../templates/learning-path/path.yaml) for shared definitions. Formal schemas, personal planning and dependency resolution software are deferred.

## Related standards

[curriculum](curriculum.md), [competency](competency.md), [assessment](assessment.md), [versioning](versioning.md), [certification](certification.md), [accessibility](accessibility.md).
