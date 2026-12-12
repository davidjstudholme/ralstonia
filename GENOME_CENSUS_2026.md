# Historical RSSC genome census: August 2026

[Repository overview](README.md) · [Metadata records](08_biosamples_metadata/)

The August census compared NCBI and PhytoBacExplorer using BioSample identifiers. Two dated metadata workbooks form the basis of this census. The workbooks' main worksheets have identical cell values, comprising 2,220 unique BioSample identifiers and 80 columns.

| Mapped resource | BioSamples |
| --- | ---: |
| NCBI only | 719 |
| Both | 565 |
| PhytoBacExplorer only | 936 |
| Total | 2220 |

![Area-proportional Venn diagram of NCBI and PhytoBacExplorer BioSample records: 719 NCBI only, 565 shared, 936 PhytoBacExplorer only.](docs/figures/rssc-genome-census-venn.svg)

**Figure 1.** Overlap between the two genome resources in the August 2026 census, matched by BioSample identifier. NCBI contains 1,284 mapped BioSamples and PhytoBacExplorer 1,501, with 565 shared and 2,220 in the union. Circle and overlap areas are proportional to the counts; shared identifiers do not necessarily imply identical assembly sequences.

Of the 1,284 rows with an NCBI assembly identifier, 1,149 carry GCF prefixes and 135 carry GCA prefixes. These are counts of mapped records, not independent proof of 2,220 distinct biological strains or sequence-distinct assemblies.

## NCPPB reconciliation

The additional mapping worksheet in the 14 August workbook contains 210 distinct numeric NCPPB identifiers. Counts based on nonblank BioSample and assembly fields are:

| Category | Workbook | Earlier reported summary |
| --- | ---: | ---: |
| NCBI only | 4 | 4 |
| Both | 16 | 16 |
| PhytoBacExplorer only | 100 | 100 |
| BioSample without mapped assembly | 15 | 15 |
| No mapped BioSample or assembly | 75 | 70 |
| Total | 210 | 205 |

The five-record discrepancy remains unresolved. Catalogue entries can include aliases, placeholders and taxa outside RSSC; neither count should automatically be interpreted as unique RSSC strains. Missing links are not evidence of absence of sequencing.

See [historical TSV snapshot](08_biosamples_metadata/RSSC-assemblies-13-august-2026.tsv) and [mapping records](08_biosamples_metadata/mapping-ncppb-to-biosamples.tsv). The underlying inventories are historical snapshots.

## Identifier provenance

A metadata reconciliation issue established that a PhytoBacExplorer strain barcode and its assembly barcode are different identifiers. An example was strain RAL_AA0011AA and downloaded filename RAL_AA0043AA_AS.result.fasta.gz. This mismatch alone does not demonstrate an erroneous download. The assembly barcode is available in Assembly Stats; Data/Save to File exports metadata for reconciliation. See [assembly download documentation](https://enterobase.readthedocs.io/en/latest/features/user-download-assemblies.html).

The [NCBI RSSC Datasets view](https://www.ncbi.nlm.nih.gov/datasets/genome/?taxon=3116862) supports tabular metadata export and column selection. GenBank and RefSeq counterparts can duplicate biological records; reconcile paired accessions and versions rather than assuming all GCA/GCF rows are interchangeable. BioSample metadata are heterogeneous; [biosample_metadata](https://github.com/stajichlab/biosample_metadata) is an additional resource. Preserve original names and distinguish culture collection aliases, BioSamples and assembly versions.

## Historical phylogenies

The historical phylogenomic analysis comprises earlier trees of 1,132 NCBI genomes and 243 complete genomes:
- [All GenBank assemblies](https://itol.embl.de/tree/14417323151201081780148809)
- [Complete genomes](https://itol.embl.de/tree/14417323152125251778653109)

### All GenBank assemblies

![Phylogeny of 1,132 RSSC genome assemblies](docs/figures/rssc-all-genbank-tree.png)

**Figure 2.** Historical phylogenomic tree of 1,132 NCBI genome assemblies. [Interactive tree in iTOL](https://itol.embl.de/tree/14417323151201081780148809).

### Complete genomes

![Phylogeny of 243 complete RSSC genomes](docs/figures/rssc-complete-genomes-tree.png)

**Figure 3.** Historical phylogenomic tree restricted to 243 assemblies classified as complete genomes. [Interactive tree in iTOL](https://itol.embl.de/tree/14417323152125251778653109).

These are earlier analysis snapshots, not the August census itself. The different sample sets should be considered when comparing the trees. See [taxonomy and nomenclature](TAXONOMY_NOTES.md).

## Additional genome metadata inventories

Two additional NCBI export workbooks were inspected. They have different scopes and should not be combined by row count alone.

| Inventory | Rows excluding headers | Unique assembly accessions | Metadata fields |
| --- | ---: | ---: | ---: |
| General Ralstonia assembly export | 2126 | 2126 | 16 |
| Complete-genome export | 234 | 234 | 5 |

The general export includes paired assembly accessions, taxon names, strain labels, sequence length, WGS project accessions, contig N50, GC percentage and CheckM completeness and contamination. The complete-genome export records accession, strain label, contig N50 and CheckM estimates. Both are historical snapshots with unspecified retrieval dates. The general export includes names outside the RSSC and may contain paired GenBank and RefSeq records; do not interpret 2,126 as a count of unique RSSC strains. The 234 entries in the complete-genome inventory are not automatically equivalent to the 243-genome phylogeny.

## Additional isolate metadata

A separate historical isolate inventory contains 390 populated records in each of two worksheets. It includes culture collection and alternative identifiers, host, year, geographic metadata and taxonomic labels. Reconciliation with the public genome census requires validation of identifiers, duplicate records and scope. The workbook is not reproduced here because it includes unpublished isolate-level metadata and free-text comments. No coordinates, private comments or personal identifiers are published by this documentation.
