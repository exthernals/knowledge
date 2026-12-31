# Knowledge classification

The catalog maintains [category definitions](categories.yaml). The [taxonomy standard](../docs/standards/taxonomy.md) and [KD-003](../docs/decisions/KD-003.md) govern subject boundaries and canonical ownership. The conceptual sequence is Category → Domain → Subdomain → Topic → Concept. Classification guides discovery. It imposes no curriculum order, directory layout or repository requirement.

## Category records

The document uses the [registry envelope](../registry/README.md#shared-structure) with schema version 1.0. The sequence is empty until M02 classification. Each entry requires a unique stable local `key`, a descriptive `title` and a `scope` stating inclusions and exclusions. Choose a short lowercase kebab-case key and retain it through title changes. Optional `parent_key` identifies one broader category. Omit it for a root. Nest categories only when the distinction aids discovery.

The [domain registry](../registry/domains.yaml) owns membership through `category_keys`. Derive category membership from those references. Domains maintain their own subdomains, topics and concepts. Shared concepts can have contextual treatments with explicit references to the canonical explanation.

## Review and evolution

Check every parent and domain reference against existing keys. Follow each parent chain to a root. Reject missing parents, self-links and repeated keys. Compare neighboring scopes and resolve overlap with domain maintainers. Record reasons for reclassification. On splits or merges, document successors, update domain references together and retain historical mappings. Never reassign a retired key to unrelated knowledge.

**Illustrative entries only.** These show a parent and child without registering either.

```yaml
schema_version: "1.0"
entries:
  - key: sample-methods
    title: Methods
    scope: General approaches to inquiry
  - key: sample-comparison
    title: Comparison
    scope: Comparing alternatives within a stated context
    parent_key: sample-methods
```
