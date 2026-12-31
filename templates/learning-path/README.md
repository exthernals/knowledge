# Starting a learning path repository

Use [KD-005](../../docs/decisions/KD-005.md) and the [path standard](../../docs/standards/learning-path.md) when a shared outcome warrants independent maintenance. Confirm eligibility, name and authorization. Adapt the [repository setup](../domain/README.md#suggested-initial-layout) for the path maintainer, including agent instructions, consent, applicable license texts and notices. Link the catalog standards from the new repository.

Use [path.yaml](path.yaml) as the authoritative definition. Reference canonical units by ID and revision. Keep integration activities and assessments with the path owner. Add a capstone when the exit requirements call for it. An individual plan selects work and schedules it privately.

## README starter

Replace prompts and use links to local files and the central catalog.

```markdown
# [Path title]

[Purpose, audience and target capability]
[Scope, maintainer role and lifecycle]

## Start here

[Path definition link and entry guidance]
[Integration activities and assessment links]

## Maintenance

[Path ID and catalog entry]
[Catalog architecture and standards links with applicable revision]
[Contribution, licensing and third-party notice links]
```

Check each required or elective route against the target competencies and exit assessments. Check prerequisite cycles, shared effort and accessible alternatives. Confirm the [path entry](../../registry/README.md#learning-paths) points to the correct definition. Apply the [shared review instructions](../README.md#review-before-use).
