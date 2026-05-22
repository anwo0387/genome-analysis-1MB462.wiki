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
<img width="509" height="2151" alt="Project Plan02 drawio" src="https://github.com/user-attachments/assets/f87bac42-c7e5-4684-9a6c-726b715856b1" />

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
Slurm jobs in `https://github.com/anwo0387/genome-analysis-1MB462`, Github <br>
<img width="203" height="792" alt="image" src="https://github.com/user-attachments/assets/4160ac2a-cc0d-4068-a7fa-23409291fde2" />

Data, output and slurm jobs on Uppmax, `/gorilla/home/anwo0387/genome-analysis-1MB462`<br>
<img width="453" height="581" alt="Screenshot 2026-05-22 151227" src="https://github.com/user-attachments/assets/3ad8d660-209d-4dc3-808d-430fa9f5a74b" /><br>
<img width="445" height="570" alt="image" src="https://github.com/user-attachments/assets/ee65852c-93c8-4e4b-bd75-4173e8608dbf" />


## Disclosure on use of AI tools
DeepL LLM was used to provide grammar and style revisions of documentation on Github.

Copilot and Uppmax Doc AI were used to write and optimise slurm jobs and solve code bugs as well as help analysing the results.