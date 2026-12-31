# Curriculum standard

## Purpose and scope

Specify the instructional structure and minimum information for domain curricula. Apply these requirements to each developed unit, including units in a partially developed curriculum.

Related decisions — [KD-003](../decisions/KD-003.md), [KD-004](../decisions/KD-004.md), [KD-007](../decisions/KD-007.md), [KD-010](../decisions/KD-010.md), [KD-017](../decisions/KD-017.md), [KD-018](../decisions/KD-018.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

Curriculum → Level → Module → Lesson → Learning Activity. A lesson is the smallest independently reusable instructional unit. An activity is an executable task. A session records an individual learner’s work privately. An objective describes an observable learning outcome. A competency describes a capability within a scope.

## Requirements

### Structure and difficulty

Use one primary curriculum per domain by default. An additional curriculum MAY serve substantially different scope, audiences or outcomes. Classify each level using [LC-001–007](../decisions/KD-004.md#difficulty).

1. Foundations — Beginner.
2. Applied Practice — Intermediate.
3. Advanced Practice — Advanced.

A domain MAY use descriptive titles alongside these classifications. Start with the levels that have substantive material. Empty levels are unnecessary. Difficulty describes instruction independently of learner proficiency.

### Minimum information

Each unit MUST define or reference the applicable information below. Use stable identities for independently addressable entities.

| Unit | Required information |
| --- | --- |
| Curriculum | Identity, title, description, domain owner, scope and exclusions, target audience, entry requirements, intended outcomes, levels, competency coverage, completion requirements, estimated effort where practical and applicable certification mappings. |
| Level | Identity, difficulty classification, learning outcomes, recommended module sequence, competency targets and completion requirements. |
| Module | Identity, scope, learning outcomes, prerequisites, ordered lesson references, competency targets, completion requirements and integration assessment where appropriate. |
| Lesson | Identity, title, learning context, difficulty, explicit prerequisites, measurable objectives, materials or curated resource references, competency mappings, activities, assessment coverage, expected evidence, completion criteria, supporting citations and verification status. |
| Learning activity | Purpose, type, relevant objectives, instructions or resource references, required resources, expected output where applicable and estimated effort where practical. |

Activities MAY be conceptual, practical, research, discussion, troubleshooting, project or reflection tasks. State the action, conditions and observable result for each objective. Declare an absence of prerequisites explicitly. Map objectives to assessment criteria. A shared assessment MAY cover multiple objectives when each is traceable.

### Progression and effort

- Mark mandatory requirements, elective choices and supplementary resources. State how many or which electives satisfy the requirement. Supplementary work is optional.
- Apply [PR-001–008](../decisions/KD-004.md#progression-rules). Satisfy mandatory prerequisites through learning or recognized prior evidence. Recommended order allows parallel study and does not require every preceding level.
- Completion MUST follow declared criteria. Lesson completion alone establishes no mastery. Assess new integrated capabilities directly.
- Separate estimated effort from personal deadlines and actual duration. Count shared work once unless repetition or reassessment is necessary.

## Recommended practice

Authors SHOULD maintain one authoritative definition per fact. Use Markdown for learner guidance and YAML for structured relationships where useful.

## Illustrative example

These fragments show an unregistered lesson concept. The identifiers are unallocated. The Markdown explains the task and the YAML records its relationships.

```markdown
### Comparing two estimates

Given two estimates and their assumptions, select one and justify the choice
using a stated constraint. Submit a short comparison naming the trade-off.
```

```yaml
lesson: "eke:lesson:sa:000001"
difficulty: Applied Practice
prerequisites: []
competency: "eke:competency:sa:000001"
assessment: "eke:assessment:sa:000001"
verification: draft
```

## Validation

Trace each objective through an activity, assessment criterion, expected evidence and completion rule. Check level classification, explicit prerequisites, resource access, citations, verification status and shared effort totals.

## Limits and deferred work

These fragments illustrate logical information only. Use the [authoring templates](../../templates/README.md) for reusable field names and layouts. Formal validation schemas remain deferred.

## Related standards

[taxonomy](taxonomy.md), [learning path](learning-path.md), [competency](competency.md), [assessment](assessment.md), [identification](identification.md), [citation](citation.md), [knowledge integrity](knowledge-integrity.md), [certification](certification.md), [accessibility](accessibility.md).
