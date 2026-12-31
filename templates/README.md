# Authoring templates

Copy a starter into the repository responsible for the work. Keep the originals here as reusable resources. The [catalog](../registry/README.md) points to approved definitions. The [taxonomy](../taxonomy/README.md) classifies subjects. Neither step follows automatically from copying a file.

## Choose a starter

Each row identifies the use, owner, governing decision and standard. Apply the shared instructions below to every starter. Comments in YAML identify optional or conditional fields. Other fields require a value or an explicit empty list where the work genuinely has none.

| Starter | Use and owner | Decision | Standard |
| --- | --- | --- | --- |
| [Domain repository](domain/README.md) | Domain maintainer establishes a subject boundary. | [KD-002](../docs/decisions/KD-002.md) | [Repository](../docs/standards/repository.md), [taxonomy](../docs/standards/taxonomy.md) |
| [Path repository](learning-path/README.md) and [path](learning-path/path.yaml) | Path maintainer combines units for shared outcomes. | [KD-005](../docs/decisions/KD-005.md) | [Learning path](../docs/standards/learning-path.md) |
| [Curriculum](curriculum/curriculum.yaml) | Domain maintainer defines the audience, scope and completion requirements. | [KD-004](../docs/decisions/KD-004.md) | [Curriculum](../docs/standards/curriculum.md) |
| [Level](level/level.yaml) | Domain maintainer groups modules by difficulty. | [KD-004](../docs/decisions/KD-004.md) | [Curriculum](../docs/standards/curriculum.md#structure-and-difficulty) |
| [Module](module/module.yaml) | Domain maintainer orders lessons around a coherent outcome. | [KD-004](../docs/decisions/KD-004.md) | [Curriculum](../docs/standards/curriculum.md#progression-and-effort) |
| [Lesson](lesson/lesson.md) and [metadata](lesson/lesson.yaml) | Domain maintainer prepares the smallest reusable instructional unit. | [KD-003](../docs/decisions/KD-003.md), [KD-004](../docs/decisions/KD-004.md) | [Curriculum](../docs/standards/curriculum.md), [accessibility](../docs/standards/accessibility.md) |
| [Competency](competency/competency.yaml) | Canonical maintainer defines an observable capability. | [KD-010](../docs/decisions/KD-010.md) | [Competency](../docs/standards/competency.md) |
| [Assessment](assessment/assessment.yaml) | Domain or path maintainer defines performance criteria. | [KD-010](../docs/decisions/KD-010.md) | [Assessment](../docs/standards/assessment.md) |
| [Reference](reference/reference.yaml) | Author documents a source beside the material it supports. | [KD-016](../docs/decisions/KD-016.md) | [Citation](../docs/standards/citation.md), [knowledge integrity](../docs/standards/knowledge-integrity.md) |
| [Certification](certification/certification.yaml) | Mapping owner aligns competencies with public objectives. | [KD-017](../docs/decisions/KD-017.md) | [Certification](../docs/standards/certification.md) |

## Field conventions

- Use lowercase snake_case keys. Use strings for prose and identifiers, lists for plural fields and mappings for grouped details. Quote dates and revision strings. Each YAML starter represents one definition. Copy a sample list item for each real item or use `[]` when the list is genuinely empty.
- Replace bracketed Markdown prompts and required `null` values. Omit optional fields that do not apply. For unknown applicable metadata, retain `null` and explain the limitation. An empty sequence means a known absence in a completed definition. Remove all placeholder rows. A parseable starter is incomplete.
- Use [allocated IDs](../docs/standards/identification.md) of the form `eke:<entity-type>:<namespace>:<accession>` for `id`, `*_id` and `*_ids`. The issuing namespace survives moves and ownership changes. Use stable local keys within the parent for objectives, activities and criteria. `canonical_owner` names the responsible public role or team. Levels and modules inherit the curriculum owner. A reference number is local to the citing document.
- A `repository_url` locates a repository. A `*_file` is a repository-root-relative path within that repository. A source URL or persistent publication identifier locates external evidence. Neither names an EKE entity. Use the catalog for discovery and the owning definition for content.
- `content_revision` identifies a traceable change to an entity. `version` identifies a curriculum or path release. For reproducibility, record a [repository revision lock](../docs/standards/versioning.md) once per dependency snapshot as `repository_url` and immutable `git_commit`. A lock may cover multiple references. Review compatibility before moving it.
- Use `prerequisites` for explicit mandatory `requires` edges. Each item identifies a target and its applicable revision or lock. Set `minimum_proficiency` for competency requirements. Check cycles across repositories. Keep recommendations and navigation separate. For nonblocking relationships, add an optional `relationships` list with `relationship`, `target_id` and the revision or lock. Use `recommends`, `extends`, `integrates` or `related_to`.
- `competency_targets` pairs `competency_id` with `minimum_proficiency`. Use `estimated_effort` for a duration with units and assumptions. Count shared work once. Keep individual schedules and actual performance private.

### Locating definitions

Start with the registered curriculum, path or certification entry point. For a unit in a separate file, use the owning curriculum or path's `definition_files` list of `id` and `file` pairs. Keep this list with the owner and reuse it across references. Resolve files from the repository root. For external units, identify the host through the domain or path entry. Where the owner is ambiguous, add `repository_url` to the reference or provide an `id` and `repository_url` pair in the consuming definition's `external_sources` list.

Read the entry point and its file references at the same locked commit. Check the target ID and any specified content revision against the retrieved definition. If a target cannot be located, report the unresolved reference before treating a prerequisite as satisfied. Preserve historical locations when migrating.

### Connecting the definitions

- Place `revision_locks` on the consuming curriculum or path as a list of repository URL and commit pairs. Resolve each target through its owning repository. Where the lock fixes the target revision, omit the individual revision. For a draft, identify the working revision and document any reproducibility limits.
- In `components`, use `lesson_id` for modules and `target_id` for paths. For elective groups, add an `elective_rules` item with `elective_group` and `required_count`. Keep the count within the available choices. Required components govern completion. Only explicit prerequisites block progression.
- Link a lesson's `objectives` to activities and assessment coverage through `objective_keys`. In an assessment rubric, pair the owning unit's `target_id` with its local `objective_key`. For a broader outcome, use a stable local key for the corresponding outcome in the owning unit. Within an assessment coverage item, list rubric keys under `expected_evidence` to point to the evidence specified by those criteria. Map path integration activities directly to competencies.
- Use conceptual, practical, research, discussion, troubleshooting, project or reflection activities. For a lesson, give each task a heading keyed to the activity and link to it from `instructions`. Use the same local reference numbers in the lesson, its materials and any supporting reference records.
- Use the [proficiency scale](../docs/standards/competency.md#proficiency) for performance expectations. Level 0 requires an assessment. An unassessed learner has no numeric proficiency. Keep difficulty independent of proficiency. Apply the portability checks before recognizing prior learning.
- For numerical scoring, 80 out of 100 is an optional recommendation. Justify the threshold. For non-numeric scoring, omit `scoring` and specify passing criteria. A failed or unverified mandatory critical criterion always prevents a pass. Keep attempts, results and actual evidence private.
- Use [content review states](../docs/standards/knowledge-integrity.md#content-quality-states) for verification. Record review scope, date, method, relevant revisions and limitations before claiming verification. For a source, check the passage and rights separately. A citation grants no permission. AI output alone is insufficient evidence.
- Use [coverage states](../docs/standards/certification.md#mapping-status) for individual public objectives. Record gaps and justify coverage against the blueprint. Disclose the denominator, scope, mapping revision and treatment of partial coverage for calculations. Coverage establishes neither proficiency nor exam readiness. Keep certification optional and exclude confidential exam material and unauthorized courseware.

## Copying to another repository

Copy the starter content only. Replace prompts and remove instructional comments. Keep local links relative to the destination document. Replace catalog links with the approved public catalog URL and document path. Record the applicable standards revision in the destination README. For a reproducible reference, use the full catalog commit ID and link to the files at that commit. Check links from the destination root and from each nested document.

## Review before use

1. Check required fields, scope, ownership, applicable revisions and links. Confirm parent and child references agree. Trace every objective through practice, assessment criteria, expected evidence and completion requirements. Check that electives offer a viable route.
2. Confirm that sources support the cited claims. Record actual review scope and limits. Keep new content in `draft` until review. Distinguish verification, repository lifecycle and certification coverage. Illustrative fragments and placeholders establish no allocation, registration or verification.
3. Follow [governance](../docs/standards/governance.md), [AI authoring](../docs/standards/ai-authoring.md) and the [contribution declaration](../CONTRIBUTING.md#contribution-declaration). Require maintainer review of AI-assisted contributions. Keep personal, confidential, client and restricted commercial material out of public definitions.
4. Apply the [licensing policy](../docs/standards/licensing.md) to each contribution. Authorized original educational works use CC0-1.0 and authorized original software uses 0BSD. Preserve third-party terms and notices. EKE authors must cite supporting sources. Downstream attribution remains voluntary under the selected terms. Obtain explicit publication authorization.
