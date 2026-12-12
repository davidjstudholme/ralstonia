# Historical RSSC genome census: August 2026

[Repository overview](README.md) · [Metadata records](08_biosamples_metadata/)

The August census compared NCBI and PhytoBacExplorer using BioSample identifiers. Sources: author-provided workbooks RSSC-assemblies-13-august-2026.xlsx and RSSC-assemblies-14-august-2026.xlsx, and the 4 November 2026 meeting presentation (slides 2–13). The workbooks' main worksheets have identical cell values, comprising 2,220 unique BioSample identifiers and 80 columns.

| Mapped resource | BioSamples |
| --- | ---: |
| NCBI only | 719 |
| Both | 565 |
| PhytoBacExplorer only | 936 |
| Total | 2220 |

Of the 1,284 rows with an NCBI assembly identifier, 1,149 carry GCF prefixes and 135 carry GCA prefixes. These are counts of mapped records, not independent proof of 2,220 distinct biological strains or sequence-distinct assemblies.

## NCPPB reconciliation

The additional mapping worksheet in the 14 August workbook contains 210 distinct numeric NCPPB identifiers. Counts based on nonblank BioSample and assembly fields are:

| Category | Workbook | November slides 8–13 |
| --- | ---: | ---: |
| NCBI only | 4 | 4 |
| Both | 16 | 16 |
| PhytoBacExplorer only | 100 | 100 |
| BioSample without mapped assembly | 15 | 15 |
| No mapped BioSample or assembly | 75 | 70 |
| Total | 210 | 205 |

The five-record discrepancy remains unresolved. Catalogue entries can include aliases, placeholders and taxa outside RSSC; neither count should automatically be interpreted as unique RSSC strains. Missing links are not evidence of absence of sequencing.

See [historical TSV snapshot](08_biosamples_metadata/RSSC-assemblies-13-august-2026.tsv) and [mapping records](08_biosamples_metadata/mapping-ncppb-to-biosamples.tsv). The supplied Excel workbooks were inspected but are not reproduced here.

## Identifier provenance

Correspondence of 31 July–3 August 2026 clarified that a PhytoBacExplorer strain barcode and its assembly barcode are different identifiers. An example was strain RAL_AA0011AA and downloaded filename RAL_AA0043AA_AS.result.fasta.gz. This mismatch alone does not demonstrate an erroneous download. The assembly barcode is available in Assembly Stats; Data/Save to File exports metadata for reconciliation. See [assembly download documentation](https://enterobase.readthedocs.io/en/latest/features/user-download-assemblies.html).

The [NCBI RSSC Datasets view](https://www.ncbi.nlm.nih.gov/datasets/genome/?taxon=3116862) supports tabular metadata export and column selection. GenBank and RefSeq counterparts can duplicate biological records; reconcile paired accessions and versions rather than assuming all GCA/GCF rows are interchangeable. BioSample metadata are heterogeneous; [biosample_metadata](https://github.com/stajichlab/biosample_metadata) is an additional resource. Preserve original names and distinguish culture collection aliases, BioSamples and assembly versions.

## Historical phylogenies

The November presentation (slides 4–6) describes earlier trees of 1,132 NCBI genomes and 243 complete genomes:
- [All GenBank assemblies](https://itol.embl.de/tree/14417323151201081780148809)
- [Complete genomes](https://itol.embl.de/tree/14417323152125251778653109)

These are earlier analysis snapshots, not the August census itself. See [taxonomy discussion](TAXONOMY_NOTES.md).
