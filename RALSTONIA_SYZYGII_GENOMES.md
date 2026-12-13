# NCPPB Ralstonia syzygii genome resources

[Repository overview](README.md)

Historical genome release record, dated 21 October 2026. Long- and short-read sequencing was reported for the four newly released assemblies. Release status and assembly levels are as recorded at that time, not independently verified current database values.

| Strain | Subspecies | BioSample | WGS master | GCA assembly | Notes |
| --- | --- | --- | --- | --- | --- |
| NCPPB 3219 | indonesiensis | SAMN56505471 | [JCEYSN000000000](https://www.ncbi.nlm.nih.gov/nuccore/JCEYSN000000000) | — | Release reported 21 Oct |
| NCPPB 3445 | syzygii | SAMN56505472 | [JCEYSM000000000](https://www.ncbi.nlm.nih.gov/nuccore/JCEYSM000000000) | — | Release reported 21 Oct |
| NCPPB 3792 | syzygii | SAMN56505473 | [JCEYSL000000000](https://www.ncbi.nlm.nih.gov/nuccore/JCEYSL000000000) | — | Megaplasmid incompletely assembled |
| NCPPB 3983 | indonesiensis | SAMN56505474 | [JCEYSK000000000](https://www.ncbi.nlm.nih.gov/nuccore/JCEYSK000000000) | — | Release reported 21 Oct |
| NCPPB 3725 | celebesensis | SAMN42180103 | — | [GCA_041734965.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_041734965.1/) | Complete genome; 3 reported chromosomes |
| NCPPB 3727 | celebesensis | SAMN42180105 | — | [GCA_041734835.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_041734835.1/) | Complete genome; 4 reported chromosomes |
| NCPPB 3728 | celebesensis | SAMN42180106 | — | [GCA_041228115.3](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_041228115.3/) | Complete genome; 3 reported chromosomes |
| NCPPB 3726 | celebesensis | SAMN42180104 | — | — | Sequenced; complete assembly not achieved in reported work |

The earlier three complete assemblies belong to [PRJNA1130007](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1130007). The BioSample for 3726 is also present in the August mapping workbook. Chromosome counts reproduce the source inventory's field label and do not establish biological replicon classification.

## Extrachromosomal sequence observations

The genome records include four linear phage-like sequences: [CP168753.1](https://www.ncbi.nlm.nih.gov/nuccore/CP168753.1), [CP169243.1](https://www.ncbi.nlm.nih.gov/nuccore/CP169243.1), [CP168750.1](https://www.ncbi.nlm.nih.gov/nuccore/CP168750.1), [CP168749.1](https://www.ncbi.nlm.nih.gov/nuccore/CP168749.1).

Two small circular plasmid records were also reported: [JCEYSL010000004.1](https://www.ncbi.nlm.nih.gov/nuccore/JCEYSL010000004.1) and [JCEYSM010000003.1](https://www.ncbi.nlm.nih.gov/nuccore/JCEYSM010000003.1). These observations motivate comparative studies of extrachromosomal diversity; topology, biological function and host range should not be inferred solely from sequence annotation. These observations do not establish prevalence across the species complex.

Related assembly provenance: [central bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes).

## Exeter sequencing QC

[Exeter project 12037](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/exeter-12037-12297) reports the following values for numeric labels matching these collection numbers. The links are provisional. The reports alone cannot tie a read set to a specific deposited assembly.

| NCPPB number | Raw Illumina R1 (million) | Q30 bases after filtering (%) | Nanopore yield (Mb) | Read N50 (bp) |
| --- | ---: | ---: | ---: | ---: |
| 3219 | 11.2 | 97.3 | 3192 | 6454 |
| 3445 | 12.6 | 97.2 | 2276 | 11455 |
| 3792 | 10.1 | 97.2 | 1301 | 10698 |
| 3983 | 9.5 | 97.4 | 1361 | 6804 |
