# Starting a domain repository

Use this guide after the [domain boundary](../../docs/standards/taxonomy.md) is approved. Apply [KD-002](../../docs/decisions/KD-002.md) and the [repository standard](../../docs/standards/repository.md) to justify independent maintenance. Confirm the name and authorization before provisioning. Registration alone establishes a subject owner.

## Suggested initial layout

| File or area | Action |
| --- | --- |
| `README.md` | Adapt the starter below. Link the central catalog and the local curriculum when available. |
| `AGENTS.md` | Specify local responsibilities, review and authorization limits. Link the catalog's [agent instructions](../../AGENTS.md), architecture and applicable standards. |
| `CONTRIBUTING.md` | Explain review and corrections. Retain the [contribution declaration](../../CONTRIBUTING.md#contribution-declaration) and evidence requirements. |
| `docs/standards/licensing.md` | Apply the [licensing policy](../../docs/standards/licensing.md) to the actual approved scope. Preserve exclusions and file-specific terms. |
| `LICENSE` and `LICENSES/` | Copy the applicable verified texts unchanged from the catalog. Use [CC0-1.0](../../LICENSE) for authorized original education and [0BSD](../../LICENSES/0BSD.txt) for identified authorized original software. Preserve the [CC0 copy](../../LICENSES/CC0-1.0.txt) if referenced. |
| `THIRD_PARTY_NOTICES.md` | Inventory actual material, provenance and applicable notices. Review the [catalog guidance](../../THIRD_PARTY_NOTICES.md) and write a local inventory. |
| `curriculum.yaml` | Start the primary [curriculum](../curriculum/curriculum.yaml) when content exists. Add levels, modules and lessons as needed. |
| `competencies/`, `assessments/`, `references/` | Add canonical definitions using the [starters](../README.md). References may live alongside lessons. |
| `examples/`, `labs/` | Optional. Document resources, costs, alternatives and applicable rights. |

Create directories only for actual material. Follow the [copying instructions](../README.md#copying-to-another-repository) for the central [architecture](../../docs/architecture.md) and [standards](../../docs/architecture.md#standards). Keep local content under domain maintenance. Check local license links against the files copied. Identify approved software with `SPDX-License-Identifier: 0BSD` where applicable. Preserve third-party terms and exclude restricted material.

## README starter

Copy this block and replace prompts. Omit the curriculum link until it resolves.

```markdown
# [Domain title]

[Purpose and primary learning objectives]

## Scope

[Included subjects, exclusions and neighboring domains]
[Canonical responsibility and maintainer role]

## Learning

[Audience, entry requirements and accessible practice options]
[Primary curriculum link or current development status]

## Maintenance

[Domain ID, lifecycle and catalog entry]
[Catalog architecture and standards links with applicable revision]
[Contribution, licensing and third-party notice links]
```

## Review

Verify the [domain entry](../../registry/README.md#domains) against the local scope, ownership, repository location and curriculum ID. Update the entry when provisioning or moving content. Check all links, notices and authorization using the [shared review instructions](../README.md#review-before-use).
