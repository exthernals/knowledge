# Identification standard

## Purpose and scope

Identify independently addressable EKE entities across revisions, repositories and ownership changes.

Related decisions — [KD-003](../decisions/KD-003.md), [KD-008](../decisions/KD-008.md), [KD-009](../decisions/KD-009.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

An identifier names an entity. Its namespace identifies the original issuer. Its accession is the sequential number issued within an entity type and namespace. A location or display name helps readers find it.

## Requirements

Use `eke:<entity-type>:<namespace>:<accession>`. The prefix `eke` identifies the ecosystem. Initial controlled types are `domain`, `curriculum`, `level`, `module`, `lesson`, `competency`, `assessment`, `path` and `certification`. Additional types MAY be introduced with a documented need and governance review.

- Maintainers MUST use registered, stable namespaces. An identifier MUST NOT encode a mutable title, difficulty, order, file path, current repository location or learner identity.
- Allocate positive sequential decimal accessions within each type and namespace, padded with leading zeros to at least six digits. Preserve the full digits when the sequence grows beyond six. Check the allocation history for collisions before issuing the next value. Never reuse an allocated identity.
- Preserve the full identifier through renaming, reordering, relocation and ownership transfer. Record the current owner and location separately.
- For splits, merges and replacements, document which scope continues and which new entities need new identities. Retain mappings from retired identities to successors, including the affected scope and revision. Deprecation MUST preserve historical references and identify any replacement. A mapping alone establishes no competency equivalence.
- Use stable local identifiers within the parent entity for nested objectives or activities that need independent references. Paragraphs, small concepts and citations need no global allocation.

## Recommended practice

Maintainers SHOULD coordinate allocations before editing shared records. Preserve accessions as text in structured data to retain leading zeros.

## Illustrative example

These examples illustrate syntax only. They reserve no namespaces or identities. The lesson, competency and assessment identifiers also appear in the illustrative curriculum fragments.

```text
eke:lesson:sa:000001
eke:competency:sa:000001
eke:assessment:sa:000001
eke:path:devsecops:000001
```

The first three share an accession but have different types.

## Validation

Check the prefix, controlled type, registered issuer, positive padded accession and uniqueness of the full identifier. Confirm that a move still resolves to the same entity and that retired references remain traceable.

## Limits and deferred work

The [namespace guide](../../registry/README.md#namespaces) defines registration and issuer responsibilities. Actual allocations remain deferred. These examples are unallocated.

## Related standards

[repository](repository.md), [taxonomy](taxonomy.md), [versioning](versioning.md), [competency](competency.md).
