# Architecture decision records

These records are the authoritative account of EKE architecture. Start with the [architecture overview](../architecture.md) for the system context. Use the [roadmap](../roadmap.md) for delivery progress.

## Reading a decision

**Decision status** describes the standing of the direction.

- **Proposed** — awaiting a decision.
- **Accepted** — approved as architectural direction.
- **Superseded** — replaced by a linked decision.
- **Deprecated** — discouraged for new work while older uses may remain.
- **Rejected** — considered and declined.

**Implementation status** describes evidence of delivery. Implementation and validation each require evidence beyond architectural acceptance.

- **Not started** — the capability has no implementation evidence.
- **Partially implemented** — some requirements are in place, with gaps recorded in the ADR.
- **Implemented** — the agreed scope is in place.
- **Validated** — checks against the agreed scope have documented results.

**Approval basis** records how the direction was accepted. Explicit owner acceptance covers the first four decisions and revised licensing decision. Delegated design records acceptance of architectural direction through delegation. The final three decisions also reflect explicit owner requirements for evidence, certification alignment and accessibility.

## Decision inventory

The related records show design relationships. Mandatory learning dependencies are defined separately.

| Record | Decision summary | Decision status | Approval basis | Implementation status | Related records |
| --- | --- | --- | --- | --- | --- |
| [KD-001](KD-001.md) | Keep stewardship, learner control and commercial rights distinct. | Accepted | Explicit owner acceptance | Partially implemented | KD-006, KD-012, KD-014 |
| [KD-002](KD-002.md) | Coordinate independent repositories through one catalog. | Accepted | Explicit owner acceptance | Partially implemented | KD-001, KD-003, KD-008, KD-009, KD-015 |
| [KD-003](KD-003.md) | Reuse authoritative units and recognize compatible prior evidence. | Accepted | Explicit owner acceptance | Partially implemented | KD-002, KD-004, KD-008, KD-009, KD-010, KD-011 |
| [KD-004](KD-004.md) | Organize lessons hierarchically and express prerequisites separately. | Accepted | Explicit owner acceptance | Partially implemented | KD-003, KD-005, KD-010, KD-018 |
| [KD-005](KD-005.md) | Combine domain units around shared competency outcomes. | Accepted | Delegated design | Partially implemented | KD-003, KD-004, KD-006, KD-010 |
| [KD-006](KD-006.md) | Keep each learner’s records together under their control. | Accepted | Delegated design | Not started | KD-001, KD-007, KD-009, KD-010, KD-012 |
| [KD-007](KD-007.md) | Use readable documents, structured data and Git history. | Accepted | Delegated design | Partially implemented | KD-006, KD-008, KD-009, KD-015 |
| [KD-008](KD-008.md) | Preserve identity across changes of title, order and location. | Accepted | Delegated design | Partially implemented | KD-002, KD-003, KD-009 |
| [KD-009](KD-009.md) | Trace revisions and assess the impact of changes on recognition. | Accepted | Delegated design | Partially implemented | KD-003, KD-006, KD-008, KD-010 |
| [KD-010](KD-010.md) | Judge demonstrated capability against meaningful objectives. | Accepted | Delegated design | Partially implemented | KD-003, KD-004, KD-009, KD-016, KD-017 |
| [KD-011](KD-011.md) | Ground mentoring in records and authorize changes explicitly. | Accepted | Delegated design | Partially implemented | KD-003, KD-006, KD-010, KD-012, KD-016, KD-018 |
| [KD-012](KD-012.md) | Restrict access and review each transfer across ownership boundaries. | Accepted | Delegated design | Partially implemented | KD-001, KD-006, KD-011, KD-014 |
| [KD-013](KD-013.md) | Review contributions and record decisions and corrections. | Accepted | Delegated design | Partially implemented | KD-002, KD-014, KD-015, KD-016 |
| [KD-014](KD-014.md) | Use CC0 for education and 0BSD for software within authorized scope. | Accepted | Explicit owner acceptance | Partially implemented | KD-001, KD-012, KD-013, KD-016 |
| [KD-015](KD-015.md) | Expand only to meet demonstrated educational needs. | Accepted | Delegated design | Partially implemented | KD-002, KD-007, KD-013, KD-018 |
| [KD-016](KD-016.md) | Trace claims to evidence and describe verification limits. | Accepted | Delegated design with explicit owner requirements | Partially implemented | KD-010, KD-011, KD-013, KD-014, KD-017 |
| [KD-017](KD-017.md) | Map competencies to public objectives while keeping exams optional. | Accepted | Delegated design with explicit owner requirements | Partially implemented | KD-004, KD-010, KD-016, KD-018 |
| [KD-018](KD-018.md) | Reduce barriers to independent practice and assessment. | Accepted | Delegated design with explicit owner requirements | Partially implemented | KD-004, KD-010, KD-011, KD-017 |

## Recording future decisions

1. Check existing records and assign a unique decision identifier. Use the identifier and title as the heading.
2. Record decision status, approval basis and implementation status separately. Explain the context, drivers and documented alternatives. Identify established dependencies and link related decisions.
3. State the decision, requirements, consequences, trade-offs, risks, mitigations and implementation boundaries. Identify unresolved questions and deferred specifications.
4. Update this index and relevant navigation. Preserve the history of replaced decisions through links. Record actual approval and implementation evidence as it becomes available.
