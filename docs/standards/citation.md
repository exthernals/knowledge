# Citation standard

## Purpose and scope

Connect substantive claims in official EKE material and contributions to supporting sources. Use this convention for human-readable documents.

Related decisions — [KD-003](../decisions/KD-003.md), [KD-013](../decisions/KD-013.md), [KD-014](../decisions/KD-014.md), [KD-016](../decisions/KD-016.md). See the [EKE requirement terms](../architecture.md#standards).

## Terminology

A citation points to evidence. Attribution credits a creator. Permission authorizes a use. Licensing sets terms. A quotation reproduces exact expression, independent synthesis explains ideas in original words and an adaptation transforms existing expression.

## Requirements

- Use numbered inline citations, such as `[1]`, with a matching reference list by default. Numbers MAY be local to a lesson or document. They MUST NOT serve as global source identities.
- Place the citation beside the supported claim. Check the actual passage and identify its scope. A bibliography alone is insufficient when the connection to a major claim is unclear.
- Record applicable metadata supported by evidence. Leave unknown values unknown. Omit irrelevant fields and do not require a DOI where none exists.
- Mark quotations and adaptations clearly. Prefer direct references and independent synthesis. Citation alone grants no permission to reproduce or adapt protected expression. Preserve third-party terms, notices and required attribution under the licensing policy.

### Reference information

| Purpose | Applicable details |
| --- | --- |
| Identification | Local reference number, author or issuing organization, title, publisher and source type. |
| Edition and location | Publication or revision date, edition or technical version, relevant section, page or objective, URL and DOI or other persistent publication identifier. |
| Evidence | Supported claims or learning content, access or verification date, verification status and known limitations. |
| Rights | Applicable licensing information and required attribution where relevant. |

These authoring rules add no downstream conditions to CC0 or 0BSD original works.

## Recommended practice

Authors SHOULD cite the most precise available locator and update both inline numbers and the list when reorganizing a lesson.

## Illustrative example

Hypothetical notation only. The placeholders below identify no actual source or verification result.

```text
[Claim limited to the documented version] [1]

References
[1] [Issuing organization], [title], [revision], [section], [URL]
```

## Validation

Follow each number to its entry and check the cited passage against the claim. Confirm metadata, quotation boundaries and permissions independently. Check for dangling numbers and unsupported verification claims.

## Limits and deferred work

No global source registry or mandatory bibliographic schema is defined here.

## Related standards

[knowledge integrity](knowledge-integrity.md), [licensing](licensing.md), [governance](governance.md), [AI authoring](ai-authoring.md), [certification](certification.md).
