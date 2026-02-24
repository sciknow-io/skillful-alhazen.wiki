# Schema: Tech Recon

**Namespace prefix:** `techrecon-*`
**Schema file:** `local_resources/typedb/namespaces/techrecon.tql`

## Overview

The Tech Recon namespace extends the core Alhazen Notebook Model with types for investigating external software systems. It models systems as having components that use concepts, with data models and dependencies connecting them.

```
techrecon-investigation (collection)
├── techrecon-system (domain-thing)
│   ├── techrecon-component (domain-thing)
│   │   └── uses → techrecon-concept (domain-thing)
│   ├── techrecon-data-model (domain-thing)
│   └── depends on → techrecon-system
├── Artifacts: readme, source-file, doc-page, schema-file, model-card, file-tree
├── Fragments: code-snippet, api-spec, schema-excerpt, config-excerpt
└── Notes: architecture, design-pattern, integration, comparison, data-model, assessment
```

## Attributes

### URL Attributes
| Attribute | Value Type | Description |
|-----------|-----------|-------------|
| `techrecon-repo-url` | string | Repository URL |
| `techrecon-doc-url` | string | Documentation URL |

### System Metadata
| Attribute | Value Type | Description |
|-----------|-----------|-------------|
| `techrecon-model-id` | string | HuggingFace model ID |
| `techrecon-package-name` | string | Package name (pip/npm/cargo) |
| `techrecon-language` | string | Primary programming language |
| `techrecon-version` | string | Version string |
| `techrecon-stars` | long | GitHub stars count |
| `techrecon-last-commit` | datetime | Last commit timestamp |
| `techrecon-license-type` | string | License (MIT, Apache-2.0, etc.) |
| `techrecon-maturity` | string | experimental/alpha/beta/stable/mature/deprecated |

### Investigation Tracking
| Attribute | Value Type | Description |
|-----------|-----------|-------------|
| `techrecon-investigation-status` | string | active/paused/completed/archived |
| `techrecon-investigation-goal` | string | What we want to learn |

### Component Attributes
| Attribute | Value Type | Description |
|-----------|-----------|-------------|
| `techrecon-component-type` | string | module/service/library/plugin/API/CLI/data-store |
| `techrecon-component-role` | string | What the component does |

### Concept Attributes
| Attribute | Value Type | Description |
|-----------|-----------|-------------|
| `techrecon-concept-category` | string | algorithm/pattern/protocol/data-structure/architecture |

### Data Model Attributes
| Attribute | Value Type | Description |
|-----------|-----------|-------------|
| `techrecon-model-format` | string | JSON-Schema/RDF-OWL/TypeDB/SQL/Protobuf/GraphQL/custom |

### Source File Attributes
| Attribute | Value Type | Description |
|-----------|-----------|-------------|
| `techrecon-file-path` | string | Path within repository |
| `techrecon-file-language` | string | Language of source file |

### Assessment Attributes
| Attribute | Value Type | Description |
|-----------|-----------|-------------|
| `techrecon-integration-priority` | string | high/medium/low/none |
| `techrecon-complexity-rating` | string | trivial/moderate/complex/prohibitive |

## Entity Types

### Collection

| Type | Parent | Owns | Description |
|------|--------|------|-------------|
| `techrecon-investigation` | collection | investigation-status, investigation-goal | An investigation into a system/technology |

### Things (sub domain-thing)

| Type | Owns | Plays | Description |
|------|------|-------|-------------|
| `techrecon-system` | repo-url, doc-url, language, version, stars, last-commit, license-type, maturity, package-name | has-component:system, has-data-model:system, system-dependency:dependent/dependency | A software system/library/framework |
| `techrecon-component` | component-type, component-role, file-path | has-component:component, uses-concept:component, component-dependency:both | A module/subsystem |
| `techrecon-concept` | concept-category | uses-concept:concept | A key concept/abstraction/pattern |
| `techrecon-data-model` | model-format, doc-url | has-data-model:data-model | A data model/schema/ontology |

### Artifacts (sub artifact)

| Type | Owns | Description |
|------|------|-------------|
| `techrecon-readme` | — | Repository README content |
| `techrecon-source-file` | file-path, file-language | Source code file |
| `techrecon-doc-page` | — | Documentation page |
| `techrecon-schema-file` | model-format | Schema/model definition file |
| `techrecon-model-card` | model-id | HuggingFace model card |
| `techrecon-file-tree` | — | Repository file/directory structure |

### Fragments (sub fragment)

| Type | Owns | Description |
|------|------|-------------|
| `techrecon-code-snippet` | file-language | Extracted code snippet |
| `techrecon-api-spec` | — | API specification excerpt |
| `techrecon-schema-excerpt` | model-format | Schema excerpt |
| `techrecon-config-excerpt` | — | Configuration excerpt |

### Notes (sub note)

| Type | Owns | Description |
|------|------|-------------|
| `techrecon-architecture-note` | — | System architecture analysis |
| `techrecon-design-pattern-note` | — | Design pattern analysis |
| `techrecon-integration-note` | integration-priority, complexity-rating | Integration assessment |
| `techrecon-comparison-note` | — | Cross-system comparison |
| `techrecon-data-model-note` | — | Data model analysis |
| `techrecon-assessment-note` | integration-priority, complexity-rating | Overall assessment |

## Relations

| Relation | Roles | Owns | Description |
|----------|-------|------|-------------|
| `techrecon-has-component` | system, component | — | System contains component |
| `techrecon-uses-concept` | component, concept | confidence | Component uses concept |
| `techrecon-has-data-model` | system, data-model | — | System uses data model |
| `techrecon-system-dependency` | dependent, dependency | version | System depends on system |
| `techrecon-component-dependency` | dependent-component, dependency-component | — | Component depends on component |

## Design Decisions

1. **Investigation as Collection**: Investigations are collections that organize all related entities via `collection-membership`. This reuses the core model's grouping mechanism.

2. **System vs Component**: Systems represent entire projects/repos; components represent their internal modules. This two-level hierarchy captures architecture without over-nesting.

3. **Concepts are cross-cutting**: A concept like "miniKanren" might be used by multiple components across different systems. The `techrecon-uses-concept` relation captures this.

4. **Integration/Assessment notes carry priority and complexity**: These are the key decision attributes — they tell you at a glance whether to pursue integration.

5. **File tree as artifact**: The complete file tree is stored as a JSON artifact, not as individual entities. Claude reads it during sensemaking to identify interesting files to ingest.

## TypeQL Examples

```typeql
# Find all systems in an investigation
match
    $inv isa techrecon-investigation, has id "investigation-abc123";
    (collection: $inv, member: $sys) isa collection-membership;
    $sys isa techrecon-system;
fetch $sys: id, name, techrecon-language, techrecon-stars;

# Find components and their concepts for a system
match
    $sys isa techrecon-system, has id "system-xyz";
    (system: $sys, component: $comp) isa techrecon-has-component;
    (component: $comp, concept: $con) isa techrecon-uses-concept;
fetch $comp: name, techrecon-component-type;
    $con: name, techrecon-concept-category;

# Find high-priority integration notes
match
    $n isa techrecon-integration-note,
        has techrecon-integration-priority "high";
    (note: $n, subject: $s) isa aboutness;
fetch $s: id, name;
    $n: name, content, techrecon-complexity-rating;
```
