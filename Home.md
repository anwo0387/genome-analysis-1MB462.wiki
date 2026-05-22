# 01. Project Plan and Data Management Plan

***

# Project Plan

## Description of the project
This project aimed to reproduce and extend selected analyses from Zhou et al. (2023) using their publicly available raw data, with the objective of re‑evaluating the authors’ biological conclusions. Specifically, we will perform a de novo assembly of chromosome 3 of _Niphotrichum japonicum_ and analyze gene expression patterns under control and heat conditions.

## Goals
Using the source data provided by Zhou et al. (2023) — including Illumina DNA and RNA‑seq reads as well as Nanopore long reads — the goal of this project was to gain practical experience with bioinformatics tools commonly used for genome assembly and gene expression analysis. The workflow covered the entire analysis pipeline, from raw data preprocessing to genome assembly, read mapping, structural and functional annotation, and differential gene expression analysis. Through this process, we encountered realistic challenges typical of real‑world bioinformatics projects and developped the skills needed to address them in future academic and research settings.

### Analyses

#### Data Preprocessing

- **Quality control and trimming of Illumina DNA and RNA reads** is performed using **FastQC** for initial quality assessment, followed by **Trimmomatic** to remove adapter sequences and low-quality bases. Post‑trimming quality control is conducted to ensure sufficient read quality for downstream analyses.

#### Genome Assembly and Polishing

-   **De novo genome assembly of chromosome 3** was performed using Nanopore long reads and the assembler **Canu**, producing an initial draft assembly.
-   **Illumina DNA reads**, previously trimmed during preprocessing, were mapped to the draft assembly using **BWA** to identify sequencing errors.
-   **Assembly polishing** was carried out with **Pilon**, using the mapped Illumina reads to improve base‑level accuracy of the assembly.
-   The quality of the polished assembly was evaluated using **QUAST**, providing assembly statistics such as contiguity and length distribution. 

#### Read Mapping and Genome Annotation

-   **Illumina RNA‑seq reads** were mapped to the polished genome assembly using **HISAT2**.
-   **Structural annotation** of the genome was performed based on RNA‑seq evidence, enabling the identification of gene models, using **BRAKER3**.
-   **Assembly completeness** was assessed using **BUSCO**, by searching for conserved single‑copy orthologs.
-   **Functional annotation** was performed using **EggNOG-mapper**, assigning putative functions to predicted genes based on orthology.

#### Gene Expression Analysis

-   **Read counting** for annotated protein‑coding genes was performed using **featureCounts**.
-   **Differential gene expression analysis** was conducted using **DESeq2**, allowing the identification of genes with significant expression differences between conditions.

No 🧪 extra analyses :(

## Pipeline

![project pipeline](https://github.com/anwo0387/genome-analysis-1MB462/blob/main/Project%20Plan03.drawio.svg)

## Timeframe

| ✅ Done | Analysis | Software | Estimated Time | Time Checkpoint |
|-------|---------|---------|---------------|----------------|
| ✅ | Illumina quality control (DNA & RNA reads) | FastQC | ~1 h | . |
| ✅ | Illumina read trimming | Trimmomatic | ~8 h (DNA + RNA) | . |
| ✅ | Post-trimming quality control | FastQC | ~1 h | . |
| ✅ | Nanopore DNA assembly (Chr03) | Canu | ~17 h | ✅ **16 April** |
| ✅ | Illumina DNA read mapping | BWA | \<2 h | . |
| ✅ | Assembly polishing | Pilon | ~12 h | ✅ **21 April** |
| ✅ | Assembly quality assessment (structure) | QUAST | \<1 h | . |
| ✅ | RNA-seq read mapping | STAR | \<1 h | ✅ **5 May** |
| ✅ | Structural genome annotation | BRAKER3 | \<1 h (annotation step) | . |
| ✅ | Structural annotation quality assessment | BUSCO | \<1 h | . |
| ✅ | Functional annotation | eggNOG-mapper | ~2 h | . |
| ✅ | Read counting | HTSeq | ~12 h | ✅ . |
| ✅ | Differential gene expression | DESeq2 | \<1 h | ✅ **11 May** |

## Data Management
#### Files management
A total of 64 GB of disk space is available for this project. To use this space efficiently, symbolic links are used whenever possible, particularly for raw input data, in order to avoid unnecessary duplication.

Large intermediate files generated during the analysis are removed once they are no longer needed and after results have been validated. To further reduce storage usage, large files such as FASTQ, SAM, and BAM files are stored in compressed format. Files are decompressed on the fly during processing, whenever supported by the software, to minimize disk usage while maintaining reproducibility.

### Directories Structure

```
genome_analyses/
├── analyses/
│   ├── 01_preprocessing/
│   │   ├── fastqc_trimmed/
│   │   ├── fastqc_raw/
│   │   └── trimming/
│   │
│   ├── 02_genome_assembly/
│   │   ├── canu_settings/
│   │   ├── pilon_settings/
│   │   ├── quast_settings/
│   │   │   └── quast_report/
│   │   └── merqury_settings/
│   │       └── merqury_report/
│   │
│   ├── 03_mapping/
│   │   └── star_settings/
│   │
│   ├── 04_annotation/
│   │   ├── braker3_settings/
│   │   ├── BUSCO_settings/
│   │   │   └── BUSCO_report/
│   │   └── eggNOGmapper_settings/
│   │
│   ├── 05_gene_expression/
│   │   ├── HTSeq_settings/
│   │   └── DESeq2_settings/
│   │       └── DESeq2_report/
│   │
│   └── 06_transposable_element_expression/
│       ├── repeatmodeler_settings/
│       ├── repeatmasker_settings/
│       ├── TE_featureCounts_settings/
│       └── TE_DESeq2_settings/
│
├── code/
│   ├── 00_gather_data.sh
│   ├── 01_preprocessing.sh
│   ├── 02_genome_assembly.sh
│   ├── 03_mapping.sh
│   ├── 04_annotation.sh
│   ├── 05_gene_expression.sh
│   └── 06_transposable_element_expression.sh
│
└── data/
    ├── 01_preprocessing/
    │   ├── illumina_DNA_trimmed/
    │   └── illumina_RNA_trimmed/
    │
    ├── 02_genome_assembly/
    │   ├── long_reads_assembly/
    │   └── polished_genome_assembly/
    │
    ├── 03_mapping/
    │   └── RNA_mapping/
    │
    ├── 04_annotation/
    │   ├── structural_annotation/
    │   └── functional_annotation/
    │
    ├── 05_gene_expression/
    │   └── HTSeq_counts/
    │
    └── 06_transposable_element_expression/
        ├── repeat_annotation/
        ├── TE_counts/
        └── TE_differential_expression/

```

## Disclosure on use of AI tools
DeepL LLM was used to provide grammar and style revisions of documentation on Github.

Copilot and Uppmax Doc AI were used to write and optimise slurm jobs and solve code bugs as well as help analysing the results.