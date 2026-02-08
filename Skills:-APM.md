# Skills: APM (Algorithm for Precision Medicine)

The `/apm` skill helps investigate rare diseases following Matt Might's Algorithm for Precision Medicine. Claude acts as a diagnostic detective, building a knowledge graph from symptoms through molecular diagnosis to therapeutic strategy.

## Overview

The APM is a two-phase systematic approach:

1. **Phase 1 (Diagnostic)** — Symptoms to molecular diagnosis
2. **Phase 2 (Therapeutic)** — Mechanism of harm to treatment

This skill follows the curation pattern:

1. **Foraging** - Discover evidence (clinical reports, ClinVar, OMIM, gnomAD, literature)
2. **Ingestion** - Script stores raw records as artifacts
3. **Sensemaking** - Claude reads artifacts, extracts clues, creates interpretive notes
4. **Analysis** - Query across notes to build diagnostic/therapeutic reasoning chains
5. **Reporting** - Investigation status, ACMG evidence tables, therapeutic options

## Quick Start

### Start an Investigation

```
You: I have a patient with alacrima, seizures, developmental delay, and elevated liver enzymes.
     Exome sequencing found compound heterozygous variants in NGLY1.

Claude: I'll set up this investigation.

[Creates case, phenotypes, gene, variants, disease]
[Links phenotypes to case]
[Links variants to case and gene]
[Creates diagnosis hypothesis note]

## Investigation: NGLY1 Patient Case

**Phase 1 (Diagnostic): CONFIRMED**

| Phenotype | HPO | Onset | Severity |
|-----------|-----|-------|----------|
| Alacrima | HP:0000522 | infantile | severe |
| Seizures | HP:0001250 | infantile | moderate |
| Developmental delay | HP:0001263 | infantile | moderate |
| Elevated liver enzymes | HP:0002910 | infantile | mild |

**Variants:**
| Gene | HGVS | Zygosity | ACMG |
|------|------|----------|------|
| NGLY1 | c.1201A>T (p.Arg401Ter) | compound-het | Pathogenic |
| NGLY1 | c.930+1G>A (splice) | compound-het | Pathogenic |

**Diagnosis:** NGLY1 deficiency (OMIM:615273) - CONFIRMED

**Phase 2 (Therapeutic):**
- Mechanism: Total loss of function -> absence of PNGase activity
- Therapeutic direction: Compensation (ERT, gene therapy, substrate reduction)

Shall I search the literature for therapeutic candidates?
```

### Ingest Evidence

```
You: Ingest this ClinVar record for NGLY1: https://www.ncbi.nlm.nih.gov/clinvar/variation/12345/

Claude: [Stores ClinVar record as artifact]
[Extracts pathogenicity evidence, ACMG criteria]
[Creates variant interpretation note]

Ingested ClinVar record VCV000012345.
Extracted: Pathogenic, ACMG criteria PS1, PM2, PP3.
```

### Add Phenotypes

```
You: The patient also has hypotonia and absent deep tendon reflexes.

Claude: [Adds phenotypes to case]

Added to the investigation:
- Hypotonia (HP:0001252)
- Absent deep tendon reflexes (HP:0001284)
```

### Search Literature

```
You: Search for therapeutic approaches for NGLY1 deficiency.

Claude: [Uses epmc-search skill to find papers]
[Ingests relevant papers as scilit-paper]
[Extracts mechanism claims and drug-gene interactions]

Found 3 therapeutic directions being explored:
1. Gene therapy (preclinical, mouse model)
2. Substrate reduction therapy (preclinical)
3. NGLY1 enzyme replacement (early research)
```

## The Diagnostic Chain

The APM's Phase 1 logic is captured as a chain of relations:

```
phenotype --[case-has-phenotype]--> case
case --[case-has-variant]--> variant
variant --[variant-in-gene]--> gene
variant --[variant-pathogenicity]--> disease
case --[case-has-diagnosis]--> disease
```

Each link is supported by evidence fragments and interpretive notes.

## The Therapeutic Chain

Phase 2 builds on the diagnosis:

```
variant --[mechanism-of-harm]--> gene (mechanism-type, functional-impact)
gene --[gene-encodes]--> protein
protein --[drug-target]<-- drug (therapeutic-approach)
drug --[drug-indication]--> disease
```

## Data Model

### Entities (Things)

| Type | Description |
|------|-------------|
| `apm-case` | Patient investigation |
| `apm-gene` | Gene implicated in investigation |
| `apm-variant` | Specific genomic variant |
| `apm-disease` | Disease or condition |
| `apm-phenotype` | Clinical phenotype (HPO concept) |
| `apm-protein` | Protein product |
| `apm-pathway` | Biological pathway |
| `apm-drug` | Therapeutic compound |
| `apm-disease-model` | Experimental model system |
| `apm-assay` | Functional test |

### Artifacts

| Type | Description |
|------|-------------|
| `apm-sequencing-report` | Clinical WES/WGS report |
| `apm-clinvar-record` | ClinVar entry |
| `apm-omim-record` | OMIM entry |
| `apm-gnomad-record` | Population frequency data |
| `apm-prediction-record` | In silico prediction |
| `apm-drug-record` | DrugBank/ChEMBL entry |

### Fragments

| Type | Description |
|------|-------------|
| `apm-phenotype-feature` | Phenotype mention from document |
| `apm-variant-call` | Variant from sequencing report |
| `apm-pathogenicity-evidence` | ACMG evidence item |
| `apm-drug-gene-interaction` | Drug-gene interaction |
| `apm-mechanism-claim` | Mechanism from literature |

### Notes

| Type | Purpose |
|------|---------|
| `apm-diagnosis-hypothesis-note` | Candidate diagnosis with reasoning |
| `apm-variant-interpretation-note` | ACMG variant classification |
| `apm-mechanism-analysis-note` | How variant causes disease |
| `apm-therapeutic-strategy-note` | Treatment strategy based on mechanism |
| `apm-phenotype-genotype-note` | Symptom-gene links |
| `apm-reanalysis-note` | Re-analysis when initial diagnosis fails |

## Cross-Skill Integration

- **Literature**: Use `epmc-search` to find papers about genes, variants, and diseases. Papers are stored as `scilit-paper` and linked to the investigation collection.
- **Collections**: Each investigation is a `Collection`. Use sub-collections for Phase 1 (Diagnostic) and Phase 2 (Therapeutic).
