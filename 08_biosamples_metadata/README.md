# BioSample and culture collection metadata

[Repository overview](../README.md)

This directory preserves metadata snapshots, audit records and mappings relating culture collection identifiers to public database records. Registration, sequencing and assembly deposition are separate types of evidence.

## Related records

- [Dated assembly metadata snapshot](RSSC-assemblies-13-august-2026.tsv)
- [NCPPB-to-BioSample mapping](mapping-ncppb-to-biosamples.tsv)
- [NCPPB metadata](ncppb-metadata.tsv)
- [Additional genome metadata](../99_genomes_metadata/)

## Provenance and interpretation

This is a research record, not an independently validated diagnostic resource. Preserve original sample identifiers, versioned accessions and retrieval dates. Missing records do not establish biological absence. Consult the repository overview for research context.

## Recorded procedure

The recorded EDirect query retrieves BioSample UIDs and XML for NCBI taxonomy identifier 3116862 and descendants. The record includes count checks and Perl-based parsing, assembly-link retrieval, reconciliation with PhytoBacExplorer, and mapping of NCPPB strains to BioSamples. The dated census is a historical snapshot; absence from the mapping is not proof that a strain has never been sequenced.

Source: [commands.txt](commands.txt). This is a historical record; execution and outputs have not been independently validated.

## Historical census interpretation

See [August 2026 genome census](../GENOME_CENSUS_2026.md) for verified spreadsheet counts, the unresolved NCPPB count discrepancy and strain-versus-assembly barcode provenance.

The [census documentation](../GENOME_CENSUS_2026.md#additional-genome-metadata-inventories) also describes two additional assembly metadata exports and a separate isolate inventory. Their scope, record counts and identifiers are distinct from the August BioSample-based census.
