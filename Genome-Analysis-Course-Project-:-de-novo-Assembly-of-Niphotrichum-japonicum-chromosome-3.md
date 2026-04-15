# Project Plan

## Description of the project
This project aims to reproduce and extend selected analyses from Zhou et al. (2023) using their publicly available raw data, with the objective of re‑evaluating the authors’ biological conclusions. Specifically, we will perform a de novo assembly of chromosome 3 of _Niphotrichum japonicum_ and analyze gene expression patterns across a gradient of heat‑stress conditions.

## Goals
Using the source data provided by Zhou et al. (2023) — including Illumina DNA and RNA‑seq reads as well as Nanopore long reads — the goal of this project is to gain practical experience with bioinformatics tools commonly used for genome assembly and gene expression analysis. The workflow will cover the entire analysis pipeline, from raw data preprocessing to genome assembly, read mapping, structural and functional annotation, and differential gene expression analysis. Through this process, we will encounter realistic challenges typical of real‑world bioinformatics projects and develop the skills needed to address them in future academic and research settings.

### Analyses

#### Data Preprocessing

- **Quality control and trimming of Illumina DNA and RNA reads** is performed using **FastQC** for initial quality assessment, followed by **Trimmomatic** to remove adapter sequences and low-quality bases. Post‑trimming quality control is conducted to ensure sufficient read quality for downstream analyses.

#### Genome Assembly and Polishing

-   **De novo genome assembly of chromosome 3** is performed using Nanopore long reads and the assembler **Canu**, producing an initial draft assembly.
-   **Illumina DNA reads**, previously trimmed during preprocessing, are mapped to the draft assembly using **BWA** to identify sequencing errors.
-   **Assembly polishing** is carried out with **Pilon**, using the mapped Illumina reads to improve base‑level accuracy.
-   The quality of the polished assembly is evaluated using **QUAST**, providing assembly statistics such as contiguity and length distribution.

#### Read Mapping and Genome Annotation

-   **Illumina RNA‑seq reads** are mapped to the polished genome assembly using **STAR**.
-   **Structural annotation** of the genome is performed based on RNA‑seq evidence, enabling the identification of gene models, using **BRAKER3**.
-   **Assembly completeness** is assessed using **BUSCO**, by searching for conserved single‑copy orthologs.
-   **Functional annotation** is performed using **EggNOG-mapper**, assigning putative functions to predicted genes based on orthology.

#### Gene Expression Analysis

-   **Read counting** for annotated protein‑coding genes is performed using **HTSeq**.
-   **Differential gene expression analysis** is conducted using **DESeq2**, allowing the identification of genes with significant expression differences between conditions.


## Pipeline

![project pipeline](https://github.com/anwo0387/genome-analysis-1MB462/blob/week1/Project%20Plan02.drawio.png)

## Timeframe

| Analysis | Software | Time | Time Checkpoint ? |
|----------|----------|----------|----------|
| Illumina Quality Control (DNA & RNA reads)   | FastQC   | 1h   | .   |
| Illumina reads Trimming   | Trimmomatic   | 8h (DNA + RNA files)   | .   |
| Illumina Quality Control (DNA & RNA reads)   | FastQC   | 1h   | .   |
| Nanopore DNA Assembly  | Canu   | 17h   | Yes! **16 April**    |
| Illumina Reads Maping   | BWA   | <2h   | .  |
| Assembly Polishing   | Pilon   | 12h   | Yes! **21 April**   |
| Genome Assembly Quality Assessment   | QUAST   | <1h   | .   |
| RNA Maping   | STAR   | <1h   | Yes! **5 May**   |
| Structural Annotation   | BRAKER3   | <1h   | .   |
| Structural Annotation Quality Assessment   | BUSCO   | <1h   | .   |
| Functional Annotation   | EggNOGmapper   | 2h   | Yes! **11 May**   |
| Read Counting   | HTSeq   | 12h   | Yes! **13 May**   |
| Differential Gene Expression   | DESeq2  | <1h   | Yes! **19 May**   |

## Data Management
#### Files management
A total of 32 GB of disk space is available for this project. To use this space efficiently, symbolic links are used whenever possible, particularly for raw input data, in order to avoid unnecessary duplication.

Large intermediate files generated during the analysis are removed once they are no longer needed and after results have been validated. To further reduce storage usage, large files such as FASTQ, SAM, and BAM files are stored in compressed format. Files are decompressed on the fly during processing, whenever supported by the software, to minimize disk usage while maintaining reproducibility.

### Directories Structure
genome_analyses/ <br>
⊢——— analyses <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 01_preprocessing <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— fastqc_trimmed <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— fastqc_raw <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— trimming <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 02_genome_assembly <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— canu_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— pilon_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— quast_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— quast_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— quast_report <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 03_mapping <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— star_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 04_annotation <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— braker3_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— BUSCO_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— BUSCO_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— BUSCO_report <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— eggNOGmapper_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 05_gene_expression <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— HTSEq_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— DESeq2_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— DESeq2_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— DESeq2_report <br>
⊢——— code <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 00_gather_data.sh <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 01_preprocessing.sh <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 02_genome_assembly.sh <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 03_mapping.sh <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 04_annotation.sh <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 05_gene_expression.sh <br>
⊢———— data <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 01_preprocessing <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— illumina_DNA_trimmed <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— illumina_RNA_trimmed <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 02_genome_assembly <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— long_reads_assembly <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— polished_genome_assembly <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 03_mapping <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— RNA_mapping <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 04_annotation <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— structural_annotation <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— functional_settings <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— 05_gene_expression <br>
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⊢——— HTSeq_counts <br>

## Disclosure on use of AI tools
DeepL LLM was used to provide grammar and style revisions