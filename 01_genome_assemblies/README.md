# Genome assembly inventory and acquisition records

[Repository overview](../README.md)

This directory preserves historical genome inventories and records used in comparative genomic studies of the *Ralstonia solanacearum* species complex.

## Files

| File | Purpose |
| --- | --- |
| [assembly_accessions.txt](assembly_accessions.txt) | Historical list of assembly accessions |
| [assembly_accessions_all_RSc.txt](assembly_accessions_all_RSc.txt) | Broader RSSC accession inventory |
| [genomes.txt](genomes.txt) | Assembly accession-to-genome label mapping |
| [commands.sh](commands.sh) | Historical NCBI Datasets acquisition record |
| [rename_files.pl](rename_files.pl) | Historical genome naming utility |
| [SAGenomes](SAGenomes/) | Additional retained genome-related records |

## Assembly-quality flag

GCA_002549815.1 (RS 489 / CNPH-RS 489) appears in both accession inventories and is mapped to RS 489 in the genome label file. It was the subject of a request for GenBank review in August 2026. Read the [assembly-quality evidence record](../ASSEMBLY_QUALITY_GCA_002549815.1.md) before interpreting results involving this accession. Historical input lists are preserved unchanged for provenance; they should not be assumed to represent an independently validated set.

## Related records

- [Earlier comparative analyses](../03_workdir/)
- [Renamed comparative analyses](../05_workdir_renamed/)
- [BioSample reconciliation](../08_biosamples_metadata/)
- [Additional genome metadata](../99_genomes_metadata/)

The recorded commands reflect a historical software environment. The presence of an accession in a list does not establish current availability, quality or suitability for reuse.

## Recorded procedure

The command record downloads the accession inventory from NCBI Datasets, extracts the archive, and creates informative symbolic links using the retained genome-name mapping. The links are aliases, not modified genome sequences.

Source: [commands.sh](commands.sh). This is a historical record; execution and outputs have not been independently validated.
