# Additional genome metadata

[Repository overview](../README.md)

This directory preserves supplementary genome metadata records. Database records can change; retain the accession versions and retrieval date when citing them.

## Related records

- [Retained metadata table](genomes-metadata.tsv)
- [BioSample reconciliation records](../08_biosamples_metadata/)

## Provenance and interpretation

This is a research record, not an independently validated diagnostic resource. Preserve original sample identifiers, versioned accessions and retrieval dates. Missing records do not establish biological absence. Consult the repository overview for research context.

## Recorded procedure

The command record installs NCBI EDirect and invokes the retained metadata retrieval script to produce `genomes-metadata.tsv`. Retrieval dates and exact accession versions should accompany reuse.

Source: [commands.sh](commands.sh). This is a historical record; execution and outputs have not been independently validated.
