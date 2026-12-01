# Applying Linked Data Principles in Digital Water

Research data accompanying the Journal of Hydroinformatics paper, *Applying Linked Data Principles in Digital Water: A Modular Framework for Semantic Integration and FAIR-oriented Data Sharing*.

This repository provides the source observations, prepared experimental datasets and supporting semantic resources used in the study. Implementation code is not included in the current release.

## Dataset

The case study concerns the Dessel–Kwaadmechelen Canal in Flanders, Belgium. The Waterinfo export contains two measurement series:

| Series identifier | Measurement | Unit |
|---|---|---|
| `73617010` | River stage | metres |
| `73626010` | River discharge | cubic metres per second |

The source contains 350,592 rows from 7 November 2020 at 12:00 through 7 November 2025 at 11:45, sampled at 15-minute intervals. The experiment retains 350,120 finite readings and excludes 472 missing values. The `Runoff Value` column expresses discharge in litres per second; it is not an independent runoff series. Source timestamps have no declared time zone.

## Data files

All datasets are under `data/`.

| File | Contents |
|---|---|
| `Mol_Sluis_Dessel_data.csv` | Unchanged source export, including missing values and original fields |
| `canonical.csv` | Valid observations as observation identifier, sensor identifier, property identifier, timestamp and numeric value |
| `normalized.csv` | Relational observations with integer series identifier, timestamp and value |
| `normalized_series.csv` | Lookup linking series identifiers to sensor and property identifiers |
| `plain_sosa.ttl.gz` | Core observations represented with SOSA |
| `ldes_sosa.ttl.gz` | SOSA observations with materialised LDES/TREE metadata |
| `tss_ldes_15m.ttl.gz` | Snippets grouped into 15-minute windows |
| `tss_ldes_60m.ttl.gz` | Snippets grouped into one-hour windows |
| `tss_ldes_360m.ttl.gz` | Snippets grouped into six-hour windows |
| `tss_ldes_720m.ttl.gz` | Snippets grouped into twelve-hour windows |
| `tss_ldes_1440m.ttl.gz` | Snippets grouped into daily windows |
| `manifest.json` | Original input counts, representation sizes and SHA256 hashes |
| `CHECKSUMS.sha256` | Checksums for the distributed data files and semantic resources |

The compressed files can be opened with a gzip-compatible archive utility. Their contents are Turtle RDF files. The prepared representations retain the same five logical observation fields. Wider station metadata, quality flags and units are outside the evaluated five-field profile. The snippet encoding follows the study's prototype convention.

## Supporting semantic resources

`data/pipeline_resources/` contains the revised Dessel RML mapping, the original mapping retained for provenance, and SHACL shapes with explicit sensor-classification context from the paper's worked example. The original mapping emits literal sensor/property terms and is not interchangeable with the revised five-field mapping.

These resources document the semantic representations and validation constraints. Their inclusion does not establish full-dataset SHACL conformance or a deployed LDES publication service.

## Experimental context

The paper describes CSV preprocessing, semantic mapping, structural validation, snippet compaction and LDES/TREE publication design. Its controlled database experiment compares the prepared representations using PostgreSQL 19.0, Oxigraph 0.5.13 and Virtuoso Open Source 7.2.17. Database installation and software execution instructions are outside this data release.

`database_versions.json` records the database versions and original environment details. `provenance.json` records source commits, source hashes and expected retrieval counts and digests, alongside historical implementation and verification metadata. These records describe the study context; they do not imply that executable software is distributed here.

## Provenance and reuse

The unchanged source CSV comes from the pinned [Dessel source repository](https://github.com/ShehabEldeenAyman/Mol_sluis_Dessel_Usecase/tree/838e016d9b3a45df73d78a496de7330d59380d40). Observations originate from VMM/HIC through Waterinfo.

SHA256 checksums identify the distributed inputs. This repository assigns no new licence to the source observations; consult the original provider's terms for reuse. Please cite the accompanying paper when using these experimental datasets.
