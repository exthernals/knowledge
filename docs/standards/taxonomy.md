# Knowledge taxonomy standard

## Purpose and scope

Classify knowledge for discovery and assign responsibility for authoritative explanations. Use the hierarchy to describe subjects across repositories.

Related decisions — [KD-002](../decisions/KD-002.md), [KD-003](../decisions/KD-003.md), [KD-004](../decisions/KD-004.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

Category → Domain → Subdomain → Topic → Concept. A category groups subjects. A domain defines canonical responsibility and is a repository candidate. A subdomain narrows its scope. A topic groups related concepts. A concept is an individual idea.

## Requirements

- Domain definitions MUST identify maintainers, in-scope knowledge, exclusions, neighboring domains and the primary learning objectives. Use consistent terms for shared subjects and document alternate names where ambiguity matters.
- Categories impose no repository requirement. A subdomain MAY become independently managed after repository eligibility review. Topics and concepts MAY appear across lessons and domains. Classification imposes no curriculum sequence or directory layout.
- For overlapping material, maintainers MUST apply [KO-001–007](../decisions/KD-003.md#ownership-criteria) and [KR-001–010](../decisions/KD-003.md#architecture-principles). Compare the objective, domain relevance, conceptual authority, cohesion, reuse, maintenance capacity and dependency direction. Record the canonical owner and explain the choice.
- Authors MUST reference the canonical foundation. A contextual extension or integration MAY own a distinct objective. Identify that objective and distinguish the local treatment from the shared source. Canonical responsibility confers no exclusive intellectual property rights.
- Declare cross-domain prerequisites explicitly and keep domains independent of learning paths. When scope changes, review affected ownership and dependencies, preserve existing identities and document migrations.

## Recommended practice

Maintainers SHOULD resolve overlaps together before duplicating material. A short contextual recap can help learners apply a shared concept.

## Illustrative example

An illustrative classification is Mathematics → Statistics → Descriptive statistics → Measures of center → Median. A reporting lesson could reference a canonical explanation of the median and teach how to interpret it in a particular report.

## Validation

Compare the scope and exclusions of neighboring domains. Trace a shared concept to its canonical explanation and check that each extension has a distinct objective. Review changed dependencies for cycles.

## Limits and deferred work

M02 determines actual domain classifications. Small concepts need no mandatory global registry.

## Related standards

[repository](repository.md), [curriculum](curriculum.md), [learning path](learning-path.md), [identification](identification.md), [versioning](versioning.md).
