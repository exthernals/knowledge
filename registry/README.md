# Catalog registries

The catalog maintains discovery, ownership, location and lifecycle information. Domain maintainers own curricula, lessons, competencies, assessments and references. Path maintainers own path definitions and integration work. The catalog points to these sources. Each file currently has an empty `entries` sequence. Domain registration belongs to M02. The planned DevSecOps path has no allocated identity.

## Shared structure

Each YAML document has `schema_version: "1.0"` and `entries`, a sequence of mappings. The version identifies this representation only. Use the [field conventions](../templates/README.md#field-conventions). Fields listed as required must be present. Omit optional fields that do not apply. Use a public role or team for responsibility. Follow the [repository](../docs/standards/repository.md), [identification](../docs/standards/identification.md) and [governance](../docs/standards/governance.md) standards.

For domains, paths and certifications, require `id`, `namespace` and `canonical_owner`. The ID type must match the registry and its issuing namespace must match the registered key. The owner maintains the definition and may change independently of the issuer.

Require `slug` for domains, paths and support. Require `repository_name` for a reservation, proposal or existing repository. Use lowercase kebab-case without version numbers. Check the derived name across all three registries, including reservations. Exclude the catalog name `knowledge`. Use `repository_lifecycle` and `repository_maintainer` for proposals and repositories. Require `repository_url` for an existing repository and omit it for a proposal. A domain or path without a dedicated repository or proposal omits these repository fields.

Resolve definition files against `repository_url` by default. If a different repository hosts the definition, require `definition_repository_url` alongside the file. Copy discovery summaries from the owning definition when available. Check them on updates and resolve disagreements with the canonical maintainer.

For a unit below a curriculum or path entry point, follow the owner's [ID and file references](../templates/README.md#locating-definitions). Use the issuing namespace to check allocation authority. Ownership transfers can change the host without changing the namespace.

Repository lifecycle follows [KD-002](../docs/decisions/KD-002.md). Proposed means under consideration. Incubating means initial work is underway. Active means maintained and usable. Deprecated signals migration. Archived preserves history. These states are independent of content review and certification coverage.

## Entry models

### Domains

Maintain subject discovery in [domains.yaml](domains.yaml).

Register an approved subject boundary independently of provisioning. In addition to the shared fields, require `title`, `description`, `category_keys` and `canonical_responsibility` describing scope and exclusions. Use `knowledge-{domain-slug}` for the repository name when proposed. A domain with no repository plan retains its slug and omits repository details. Check category keys against the [taxonomy](../taxonomy/README.md) and resolve overlaps with neighboring maintainers.

Optional `related_domain_ids` support discovery. When a primary curriculum exists, add `curriculum_id` and `curriculum_file` together. Check the entry point against the domain definition. Update classification and location after a move without reallocating the domain.

### Learning paths

Maintain path discovery in [paths.yaml](paths.yaml).

Register an approved path for discovery. Require `title`, `description` and `domain_ids` alongside the shared fields. Use `path-{path-slug}` when proposing a repository. Confirm each domain reference. Add `path_file` when the authoritative definition exists. Verify its ID and update the pointer when it moves. Keep schedules, progress, integration activities and assessment details out of the index.

### Support

Track shared repository names and locations in [support.yaml](support.yaml).

Use the purpose slug as the local key. Require `purpose`, `responsible_role` and `kind` in addition to the name and slug. Reserve `knowledge-{purpose-slug}` only for a justified need. Check domain names before reserving. No global entity ID is needed.

- `reservation` holds a name only. Omit the URL, lifecycle and repository maintainer.
- `proposal` records a candidate with lifecycle Proposed and a maintainer. Omit the URL.
- `repository` records a confirmed location and its actual lifecycle.

Update the same entry as work progresses. Release an unused reservation after review. Preserve historical links for retired repositories.

### Certifications

Maintain certification discovery in [certifications.yaml](certifications.yaml).

Index verified public provider information for discovery. Require `official_name`, `issuing_organization`, `domain_ids`, `provider_url`, `verification_status`, `verification_scope`, `verification_date` and `verification_method` alongside the shared identity fields. Check the official source, record `known_limitations` where applicable and revisit changes. Include `blueprint_revision` or `publication_date` when available. For an unversioned blueprint, retain a traceable `source_snapshot` reference.

When a mapping exists, use `mapping_repository_url` and `mapping_file` together to locate the canonical definition built from the [certification template](../templates/certification/certification.yaml). Check that the certification ID and blueprint match. Keep objective details, coverage and eligibility with that owner. Discovery establishes no endorsement or learner readiness.

### Namespaces

Maintain namespace authority in [namespaces.yaml](namespaces.yaml).

The catalog coordinates issuing authority under [KD-008](../docs/decisions/KD-008.md). Require `namespace`, `original_issuer`, `administrator`, `allocation_owner`, `scope` and `status`. Optionally include `allocation_record_url` for a public issuer record. Register a unique stable key only for an approved entity that needs it. Check all keys including retired ones. Use a lowercase key without colons, personal identifiers or location dependencies.

- `active` permits the designated issuer to allocate. Coordinate one writer per namespace and entity type. Check the issuer's history, reserve the next positive sequential accession and pad to at least six decimal digits. Never reuse an allocation.
- `retired` stops new allocations. Retain the key, history and reference mappings permanently.

On transfer, reconcile the issuer's records before resuming allocation. Record the handover, update the administrator and allocation owner, and preserve the original issuer and existing IDs. A repository move changes locators only. The issuer maintains accession history locally. The catalog needs no per-lesson or per-assessment ledger.

### First domain registration

1. Review the proposed scope, category keys and responsible roles. Record the approval by scope and role. A proposal under review needs no allocated ID or repository.
2. For the approved domain, check the namespace list and register the issuing scope and roles as `active`. These fields require neither a domain ID nor a repository. The issuer can keep its allocation history before provisioning.
3. The allocation owner checks the issuer's history and records the next `domain` accession. Use the resulting ID and registered namespace in the domain entry. Check its category keys and canonical responsibility.
4. If a repository is proposed, check the name against domain and support entries and record the proposal with lifecycle Proposed. Add its URL only after provisioning. Add the curriculum pointer when the definition exists.

## Review and updates

Check approval, scope, rights and ownership before adding an entry. Resolve cross-references and verify locations against the canonical source. Use [versioning](../docs/standards/versioning.md) for migrations. Update affected references together and retain old-to-new mappings in the change history. Review deprecations and archival with dependents. Publication requires separate authorization.

**Illustrative fragment only.** A support name reservation has no repository URL or lifecycle. This example allocates nothing.

```yaml
schema_version: "1.0"
entries:
  - slug: sample-index
    repository_name: knowledge-sample-index
    kind: reservation
    purpose: Index shared practice resources
    responsible_role: Catalog maintainer
```
