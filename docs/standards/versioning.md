# Versioning and dependency standard

## Purpose and scope

Keep educational references reproducible and review compatibility when standards or learning material change.

Related decisions — [KD-002](../decisions/KD-002.md), [KD-003](../decisions/KD-003.md), [KD-008](../decisions/KD-008.md), [KD-009](../decisions/KD-009.md), [KD-010](../decisions/KD-010.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

Repository discovery locates a source. Entity identity names the subject. A content revision identifies a particular edit. Dependency resolution determines which referenced requirements apply. Competency compatibility asks whether earlier evidence still demonstrates the required capability.

## Requirements

### Versions and revisions

Track ecosystem standards versions, curriculum versions, learning path versions and schema versions separately. Standards govern authoring rules, curricula govern domain outcomes, paths govern composition and schemas govern data structure. An individual content revision MUST be traceable to the entity and its change history. A Git commit reference identifies a repository snapshot.

Use major, minor and patch releases for versioned standards and curricula. Paths SHOULD use the same convention for their declared requirements.

| Change | Educational meaning |
| --- | --- |
| Patch | Editorial or compatible corrective change that preserves requirements. |
| Minor | Compatible addition or extension that preserves existing learning routes. |
| Major | Incompatible change to declared requirements, structure or learning agreements. |

Assess technical corrections by their actual effect on learning. Software compatibility alone cannot establish competency compatibility.

### References and migration

- For reproducible snapshots, pin immutable Git commit identifiers. Branches and tags MAY aid discovery but MUST NOT serve as immutable references. A single repository revision lock MAY cover multiple relationships when it identifies every referenced revision unambiguously.
- Use [DR-001–008](../decisions/KD-003.md#relationships-and-dependencies). A navigation link imposes no prerequisite. Mandatory dependencies MUST be acyclic and use the smallest meaningful unit or competency. Identify the target, relationship and applicable revision. Resolve only the relevant dependency chain.
- Before migrating, compare affected objectives, prerequisites, competency scope, evidence and assessment criteria. Record compatible references, replacements, gaps and required reassessments. Keep old references traceable and review dependent material before switching revisions.
- A version change MUST NOT automatically discard prior recognition. Require reassessment only where the impact or an applicable freshness rule warrants it.

## Recommended practice

Maintainers SHOULD explain changes in terms of what learners need to do differently. Review pinned material for relevant corrections.

## Illustrative example

A spelling correction can be a patch. An optional practice exercise can be a minor addition. A new mandatory independent demonstration can require a major release. Earlier evidence may still satisfy unaffected competencies.

## Validation

Trace a reference to the intended entity and revision. Follow mandatory edges to check for cycles. Compare the migration record with changed objectives and verify that each reassessment has a specific reason.

## Limits and deferred work

Release files, tags, compatibility databases and dependency tooling are deferred.

## Related standards

[identification](identification.md), [repository](repository.md), [learning path](learning-path.md), [competency](competency.md), [assessment](assessment.md).
