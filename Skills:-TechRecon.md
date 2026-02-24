# Skills: TechRecon

**Systematically investigate external software systems, libraries, frameworks, and computational tools.**

## Overview

The TechRecon skill enables structured investigation of external software systems. It follows the curation design pattern (foraging → ingestion → sensemaking → analysis → reporting) to build a knowledge graph of systems, their architecture, data models, and integration potential.

**Use cases:**
- Evaluating a library before adopting it
- Understanding a complex open-source system's architecture
- Comparing multiple tools for a specific purpose
- Assessing integration feasibility with your own systems
- Documenting findings from technical research

## Quick Start

```bash
# 1. Start an investigation
uv run python .claude/skills/techrecon/techrecon.py start-investigation \
    --name "mediKanren" \
    --goal "Understand architecture and data model for APM integration"

# 2. Ingest a GitHub repository
uv run python .claude/skills/techrecon/techrecon.py ingest-repo \
    --url "https://github.com/webyrd/mediKanren" \
    --investigation "investigation-abc123"

# 3. Ask Claude to analyze (sensemaking)
# Claude reads the artifacts and creates structured notes

# 4. Query results
uv run python .claude/skills/techrecon/techrecon.py show-system --id "system-xyz"
uv run python .claude/skills/techrecon/techrecon.py show-architecture --id "system-xyz"
```

## Workflow

### Phase 1: Foraging
User identifies systems to investigate — GitHub repos, documentation sites, HuggingFace models.

### Phase 2: Ingestion
The script fetches content and stores it as artifacts:
- `ingest-repo` — Fetches README + file tree from GitHub API
- `ingest-doc` — Fetches and parses an HTML documentation page
- `ingest-source` — Fetches a source code file (handles GitHub blob URLs)
- `ingest-schema` — Fetches or reads a schema/model definition
- `ingest-model-card` — Fetches a HuggingFace model card

### Phase 3: Sensemaking
Claude reads the raw artifacts and extracts structured understanding:
- Identifies architectural **components** (modules, services, libraries)
- Identifies key **concepts** (algorithms, patterns, protocols)
- Maps **data models** and schemas
- Creates typed **notes** (architecture, integration, comparison, assessment)
- Extracts **fragments** (code snippets, API specs, config excerpts)

### Phase 4: Analysis
Query across the knowledge graph:
- `show-system` — Full system details with components, models, dependencies
- `show-architecture` — Component map with concept links and dependencies
- Compare systems via `comparison` notes
- Assess integration via `integration` notes with priority/complexity ratings

### Phase 5: Reporting
Claude synthesizes findings into reports:
- Architecture overviews
- Integration assessments
- Comparison matrices
- Recommendations

## Commands

### Investigation Management

| Command | Description | Key Args |
|---------|-------------|----------|
| `start-investigation` | Start a new investigation | `--name`, `--goal` |
| `list-investigations` | List investigations | `--status` |
| `update-investigation` | Update investigation status | `--id`, `--status` |

### Entity Creation

| Command | Description | Key Args |
|---------|-------------|----------|
| `add-system` | Add a software system | `--name`, `--repo-url`, `--language` |
| `add-component` | Add a component/module | `--name`, `--system`, `--type`, `--role` |
| `add-concept` | Add a key concept | `--name`, `--category` |
| `add-data-model` | Add a data model/schema | `--name`, `--system`, `--format` |

### Ingestion

| Command | Description | Key Args |
|---------|-------------|----------|
| `ingest-repo` | Ingest GitHub repository | `--url`, `--investigation` |
| `ingest-doc` | Ingest documentation page | `--url`, `--system` |
| `ingest-source` | Ingest source code file | `--url`, `--language`, `--system` |
| `ingest-schema` | Ingest schema file | `--url`/`--file`, `--format` |
| `ingest-model-card` | Ingest HuggingFace model | `--model-id` |

### Linking

| Command | Description | Key Args |
|---------|-------------|----------|
| `link-component` | Link component to system | `--system`, `--component` |
| `link-concept` | Link concept to component | `--component`, `--concept` |
| `link-data-model` | Link data model to system | `--system`, `--data-model` |
| `link-dependency` | Link system dependency | `--system`, `--dependency` |

### Queries

| Command | Description | Key Args |
|---------|-------------|----------|
| `list-systems` | List all systems | |
| `show-system` | Full system details | `--id` |
| `show-architecture` | Architecture map | `--id` |
| `list-artifacts` | List artifacts | `--status`, `--system`, `--type` |
| `show-artifact` | Show artifact content | `--id` |
| `show-component` | Component details | `--id` |
| `show-concept` | Concept details | `--id` |
| `show-data-model` | Data model details | `--id` |

### Notes, Fragments, Tags

| Command | Description | Key Args |
|---------|-------------|----------|
| `add-note` | Add typed note | `--about`, `--type`, `--content` |
| `add-fragment` | Add extracted fragment | `--type`, `--content`, `--source` |
| `tag` | Tag an entity | `--entity`, `--tag` |
| `search-tag` | Search by tag | `--tag` |

## Note Types

| Type | Purpose | Special Attributes |
|------|---------|-------------------|
| `architecture` | System architecture analysis | — |
| `design-pattern` | Design pattern/approach | — |
| `integration` | Integration assessment | `--priority`, `--complexity` |
| `comparison` | Cross-system comparison | — |
| `data-model` | Data model analysis | — |
| `assessment` | Overall system assessment | `--priority`, `--complexity` |
| `general` | General notes | — |

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `TYPEDB_HOST` | localhost | TypeDB server host |
| `TYPEDB_PORT` | 1729 | TypeDB server port |
| `TYPEDB_DATABASE` | alhazen_notebook | Database name |
| `GITHUB_TOKEN` | (none) | GitHub API token for higher rate limits |
| `ALHAZEN_CACHE_DIR` | ~/.alhazen/cache | Cache directory |

## Cross-Skill Integration

- **APM**: Investigate biomedical tools (mediKanren, Monarch, OpenTargets) to inform APM design
- **EPMC Search**: Find papers about investigated systems
- **TypeDB Notebook**: General knowledge storage complements structured techrecon data

## Files

| File | Purpose |
|------|---------|
| `.claude/skills/techrecon/SKILL.md` | Claude's skill documentation |
| `.claude/skills/techrecon/techrecon.py` | CLI script |
| `local_resources/typedb/namespaces/techrecon.tql` | TypeDB schema |
| `local_resources/skills/techrecon.yaml` | Skill manifest |
