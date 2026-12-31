# EKE architecture

The Exthernals Knowledge Ecosystem (EKE) connects open educational material, evidence of competence and learner-controlled records. The [charter](charter.md) sets the mission. This overview explains how the parts fit together. The [architecture decision records](decisions/README.md) govern design choices.

## Current scope

The catalog contains the charter, contribution and licensing policies, roadmap, accepted architecture records and authoring standards. The [registries](../registry/README.md) and [taxonomy](../taxonomy/README.md) define empty discovery and classification lists. The [templates](../templates/README.md) guide authors in the owning repositories. Federation, production entries, curricula, paths, learner workflows and AI integrations are planned. The [roadmap](roadmap.md) tracks delivery and review.

The design prioritizes affordable access, independent practice, credible evidence and the ability to reuse learning across contexts. It keeps personal and commercial responsibilities separate from public knowledge.

## Standards

These terms govern internal EKE work. **MUST** means required. **MUST NOT** means prohibited. **SHOULD** means strongly recommended. **SHOULD NOT** means normally avoid. **MAY** means optional and permitted. These terms add no conditions to downstream reuse under CC0 or 0BSD.

| Task | Standards |
| --- | --- |
| Organize and maintain knowledge | [Repository](standards/repository.md) · [Taxonomy](standards/taxonomy.md) · [Identification](standards/identification.md) · [Versioning and dependencies](standards/versioning.md) |
| Design learning and evaluate performance | [Curriculum](standards/curriculum.md) · [Learning paths](standards/learning-path.md) · [Competency](standards/competency.md) · [Assessment](standards/assessment.md) |
| Support claims and review sources | [Knowledge integrity](standards/knowledge-integrity.md) · [Citation](standards/citation.md) · [AI authoring](standards/ai-authoring.md) |
| Plan access and alignment | [Accessibility](standards/accessibility.md) · [Certification](standards/certification.md) |
| Review contributions and rights | [Governance](standards/governance.md) · [Licensing](standards/licensing.md) |

## Ownership and publication

Exthernals stewards public knowledge and community contributions. Stewardship conveys no exclusive intellectual property ownership. Learners control their records and portfolio decisions. Commercial organizations control their internal operations and products subject to applicable rights and client agreements. [KD-001](decisions/KD-001.md)

Private learning state stays outside public repositories. Limit retrieval to authorized context. Before sharing across boundaries, check rights, sanitize the material and obtain publication authorization. A private repository offers no blanket permission to store secrets or confidential client information. [KD-012](decisions/KD-012.md)

## Federated repositories

The planned topology gives independently maintained repositories one point of discovery. The arrows show coordination and reuse.

```text
Central catalog ── discovery and standards ──► Domain repositories
        │                                             ▲
        ├── discovery ──► Learning path repositories ─┘
        │                    reference domain units
        └── discovery ──► Support repositories as needed
```

The catalog coordinates classification, registries and standards. Domains own subject curricula. Paths combine units across domains for a target capability. Support repositories serve justified shared needs. Split or consolidate repositories with traceable references. Public knowledge must remain independent of private records and restricted commercial assets. [KD-002](decisions/KD-002.md)

## Knowledge and curriculum

| Model | Purpose | Structure |
| --- | --- | --- |
| Knowledge taxonomy | Classify subject matter | Category → Domain → Subdomain → Topic → Concept |
| Curriculum hierarchy | Organize instruction | Curriculum → Level → Module → Lesson → Learning Activity |
| Competency graph | Express capabilities and prerequisites | Relationships across units and domains |

Taxonomy imposes no directory layout. A lesson is the smallest independently reusable instructional unit. An activity is a task. A session records an individual learner’s work privately. Foundations, Applied Practice and Advanced Practice describe difficulty. Proficiency describes demonstrated capability. [KD-004](decisions/KD-004.md)

Each authoritative unit has a canonical maintainer. Reference it first. A contextual extension can teach a distinct application and own that objective. Integrated knowledge can combine foundations for a new outcome. Only mandatory prerequisites block progression. Navigation links and recommended sequences carry no automatic requirement. Domains cannot require a learning path. [KD-003](decisions/KD-003.md)

## Paths, assessment and learner state

A path defines entry requirements, target competencies, required and elective units, progression, integration work and exit criteria. A learner can plan a personal route using prior evidence and satisfied prerequisites. The shared path stays independent of personal schedules. [KD-005](decisions/KD-005.md)

A learning objective states an intended outcome. A competency describes a capability. An assessment definition specifies how to judge performance and what evidence to expect. The learner’s actual evidence and assessment result support a proficiency judgment. Recognition can satisfy a prerequisite without changing historical lesson completion. New integrated capabilities require assessment. [KD-010](decisions/KD-010.md)

The default is one private repository per learner for plans, progress, competency records, attempts, journals and evidence references. Public curricula define the work. Personal records capture the learner’s experience. [KD-006](decisions/KD-006.md)

## Storage and continuity

Markdown carries readable explanations. YAML represents structured definitions and relationships in the starters. Learner state remains deferred. Git records the checkpoint history. [KD-007](decisions/KD-007.md)

Stable namespaced identifiers preserve references across moves and renames. Pin revisions where reproducibility matters. Assess how changes affect prior evidence before requiring reassessment. [KD-008](decisions/KD-008.md) · [KD-009](decisions/KD-009.md)

## AI-assisted learning

AI may retrieve canonical context, explain material, help with practice and propose record updates. Repository records provide persistent context across providers. Distinguish generated explanations from authoritative content. Validate evidence and obtain authorization before applying changes. [KD-011](decisions/KD-011.md)

## Governance, evidence and rights

Maintainers review contributions, record decisions and explain corrections. Repository lifecycle and curriculum quality status are independent. [KD-013](decisions/KD-013.md)

Authors must connect substantive claims to credible sources and report the scope of verification. AI output requires independent evidence. [KD-016](decisions/KD-016.md)

Authorized original educational works use CC0-1.0. Authorized original software uses 0BSD. The [contribution guide](../CONTRIBUTING.md) requires citations and explicit consent. Downstream attribution is voluntary under these terms. Preserve third-party rights and follow the [licensing policy](standards/licensing.md). [KD-014](decisions/KD-014.md)

## Certification and access

Use public certification objectives to identify coverage and gaps. Curriculum completion conveys no certification or guarantee of exam readiness. [KD-017](decisions/KD-017.md)

Support self-paced learning, affordable practice, translation and offline access where practical. Explain equipment needs and the limits of simulations. Completion must remain possible without paid AI, paid training or certification exams. [KD-018](decisions/KD-018.md)

## Incremental delivery

Begin with the catalog and minimum standards. Develop classification, personal learning foundations, a cross-domain path and prioritized content. Use manual workflows where sufficient. Add infrastructure only in response to demonstrated needs. [KD-015](decisions/KD-015.md)
