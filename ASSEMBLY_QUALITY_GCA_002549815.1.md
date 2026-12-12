# Assembly-quality concern: GCA_002549815.1 (CNPH-RS 489)

[Repository overview](README.md) · [Genome inventory](01_genome_assemblies/README.md)

**Record date:** 19 August 2026. **Status:** evidence submitted to the GenBank submissions team; the subsequent outcome has not been established in this record.

This note documents evidence submitted to GenBank regarding a potentially chimeric public genome assembly. It records the reported observations and working explanation, not a finding of misconduct or proof of the assembly method.

## Assembly background

| Field | Information reported in the correspondence |
| --- | --- |
| GenBank assembly | [GCA_002549815.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_002549815.1/) |
| RefSeq counterpart | [GCF_002549815.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_002549815.1/) |
| Strain | CNPH-RS 489 (RS 489) |
| Reported phylotype | IIA |
| Reported assembly method | SeqMan NGen v. 14 |
| Reported sequencing platform | Illumina HiSeq 2500 |
| Reported assembly level | Complete Genome |

The strain is mentioned in [this publication](https://doi.org/10.1007/s40858-018-0255-8), which reports its phylotype. The correspondence identified no publication describing the assembly itself. Database metadata above reflect the August 2026 account, not an independently verified current database snapshot.

## Evidence presented to GenBank

### 1. Unexpected assembly contiguity

The reported complete-genome assembly level is unusual for a short-read-only RSSC assembly because repeats can prevent unambiguous resolution of chromosomes and other replicons. The historical assessment noted that ordinary short-read assemblies of these bacteria are often fragmented, giving approximately 147 contigs or scaffolds as an illustrative comparison.

This observation raises a question about the assembly or scaffolding procedure; it does not by itself demonstrate that a complete short-read assembly is impossible or that reference sequence was incorporated. A [related publication by the same authors](https://doi.org/10.1128/genomea.00982-17) describes reference-guided assembly, but is not direct evidence of the method used for RS 489.

### 2. Discordance between phylogenomic placement and reported gene content

The phylogenomic analysis described in the correspondence placed RS 489 in phylotype IIA, consistent with its published designation. However, the reported Proksee comparative visualisation showed substantially more complete alignment coverage of the assembly by phylotype IIB genomes than by the phylotype IIA genomes examined.

Accessory genome variation is expected in bacteria, but the reported combination of regions characteristic of IIB and generally absent from IIA was considered unusual given the phylogenomic placement. The assessment regarded this pattern as evidence consistent with a potentially chimeric assembly.

The historical accession is present in the repository's [accession-labelled FastTree tree](03_workdir/results/trees/Ralstonia_fasttree_using_GCAs_all.fasttree) and the [genome label mapping](01_genome_assemblies/genomes.txt). These links establish the presence of the accession in the historical records; they are not independent verification of the reported Proksee observations.

### Chromosome alignment comparison

A chromosome comparison for Rs 489 illustrates the reported coverage discordance. The accession legend includes GCA_002549815.1, GCA_002501565.1, GCA_001299555.1, GCA_001644805.2, GCA_054881635.1, GCA_054882405.1, GCA_054882375.1 and GCA_054882395.1. Two blue comparison tracks are nearly continuous, whereas four pale-green tracks exhibit repeated gaps. This is visual evidence consistent with the discordance described above, not quantitative alignment statistics or proof of the assembly mechanism.

![Comparative chromosome alignment of the RS 489 assembly](docs/figures/rs489-chromosome-comparison.png)

![Accession and colour legend for the chromosome comparison](docs/figures/rs489-comparison-legend.png)

**Figure 1.** Comparative sequence coverage of the RS 489 chromosome assembly, with the original accession legend shown separately. The near-continuous blue tracks and repeated gaps in the pale-green tracks illustrate the reported discordance in coverage. This is qualitative evidence; it does not establish the assembly procedure or quantify gene-content differences.

### 3. Proposed explanation: reference-derived sequence incorporation

The working hypothesis is that reference-guided assembly or gap filling using a phylotype IIB reference might have introduced sequence not supported by the original RS 489 reads. The proposed explanation distinguishes between representing unresolved sequence as Ns and filling gaps with reference-derived sequence, citing [RagTag](https://github.com/malonge/RagTag) as an illustration of the concept.

This is a hypothesis about the observed discordance. Neither the use of RagTag nor the identity of a specific reference sequence was established. Other explanations, including biological accessory genome variation, sample identity problems and alternative assembly artefacts, remain possible.

## Correspondence and status

GenBank requested evidence before taking action on another submitter's data, explaining that staff would review the findings and contact the submitter if the concern could be confirmed. A response setting out the evidence was sent on 19 August 2026.

The supplied correspondence does not establish that GenBank subsequently confirmed the concern, contacted the submitter, or suppressed the assembly. No claim about the current accession status is made here.

## Evidence archive and limitations

The chromosome alignment comparison provides qualitative evidence of discordant coverage. The exact comparison inputs and quantitative alignment statistics remain to be reconciled.

The historical inventories and analysis files have not been altered. This note flags the assembly for caution in interpretation; it does not establish a definitive exclusion or change the underlying scientific results.

## References

- Strain publication: https://doi.org/10.1007/s40858-018-0255-8
- Related reference-guided assembly publication: https://doi.org/10.1128/genomea.00982-17
- NCBI assembly record: https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_002549815.1/
- RagTag project (conceptual illustration): https://github.com/malonge/RagTag
