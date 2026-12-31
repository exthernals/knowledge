# Repository standard

## Purpose and scope

Define the responsibilities, naming and lifecycle of public EKE repositories. Apply this standard when proposing or changing a repository.

Related decisions — [KD-001](../decisions/KD-001.md), [KD-002](../decisions/KD-002.md), [KD-003](../decisions/KD-003.md), [KD-007](../decisions/KD-007.md), [KD-013](../decisions/KD-013.md), [KD-014](../decisions/KD-014.md), [KD-015](../decisions/KD-015.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

A repository type describes the work it owns. A lifecycle state describes its maintenance status. Content verification is tracked independently.

## Requirements

| Type | Name | Responsibility | Outside its scope |
| --- | --- | --- | --- |
| Catalog | `knowledge` | Coordinate standards, classification, discovery and registries in one central repository. | Full copies of domain curricula and personal records. |
| Knowledge domain | `knowledge-{domain-slug}` | Maintain canonical subject knowledge and curricula. | Cross-domain path coordination and unrelated tools. |
| Learning path | `path-{path-slug}` | Compose units and assess integrated outcomes. | Duplicating domain foundations or managing learner schedules. |
| Support | `knowledge-{purpose-slug}` | Provide a justified shared capability. | Owning domain curricula or unrelated services. |

### Creation and registration

- Proposals MUST address [eligibility RE-001–008](../decisions/KD-002.md#repository-eligibility) and [principles RP-001–008](../decisions/KD-002.md#architecture-principles). Explain the distinct responsibility, learning scope and maintenance capacity. Use judgment and obtain owner authorization before creation.
- Names MUST follow [RN-001–008](../decisions/KD-002.md#naming-rules). Use descriptive lowercase kebab-case without versions or learner identities. Prefer a subject boundary over a tool name unless the technology independently warrants a domain.
- The catalog MUST check names across all types and reserve support names before creation. Register each authorized repository with its name, type, location, scope, responsible maintainer and lifecycle. Record changes to those details.
- Each repository MUST explain its purpose, exclusions, ownership, status, applicable architecture and standards, contribution process, license scope and third-party notices. Provide navigation to its content and identify the authoritative source for each definition.
- Use Markdown for explanations, YAML for structured metadata and Git for change history. Organize material by type. Domain repositories follow the curriculum standard, paths follow the path standard and support repositories document their use and dependencies.

### Lifecycle and migration

| State | Maintenance expectation |
| --- | --- |
| Proposed | Review purpose, ownership and feasibility before creation. |
| Incubating | Develop initial content and check boundaries and references. |
| Active | Maintain usable material and review changes. |
| Deprecated | Explain the reason, replacement if available and migration options. |
| Archived | Preserve historical references and indicate that routine maintenance has ended. |

Maintainers MUST record lifecycle changes. Before renaming, splitting or consolidating, identify affected units and dependents, agree on destination ownership and preserve identities. Update catalog locations and dependent references, retain old-to-new mappings and check historical references before retiring the old location.

## Recommended practice

Use the smallest structure that supports the current work. A repository SHOULD NOT contain empty directories, unused tooling or speculative components.

## Illustrative example

A proposed support repository and a domain both seek `knowledge-tooling`. Compare responsibilities and choose a distinct purpose slug before reserving the support name. This example reserves no name.

## Validation

Check the catalog entry against the repository, test name uniqueness and inspect the scope, license declarations and content navigation. Follow one migrated reference from its former location to the intended revision.

## Limits and deferred work

Use the [registry guide](../../registry/README.md) and [repository starters](../../templates/README.md) for the initial representation. Creation remains demand-driven.

## Related standards

[taxonomy](taxonomy.md), [curriculum](curriculum.md), [learning path](learning-path.md), [identification](identification.md), [versioning](versioning.md), [governance](governance.md), [licensing](licensing.md).
