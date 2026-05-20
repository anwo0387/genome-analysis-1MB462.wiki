# Methods #
----
## A. Data Preprocessing ##

### 1. Reads Quality Control ###
Quality control of the Illumina DNA and RNA reads was performed using **FastQC** to detect potential issues in downstream analyses. It evaluates read-level sequencing quality, including base quality scores, GC content, and sequence duplication levels. <br>
An aggregated overview of quality metrics across all samples was generated with **MultiQC** for both RNA and DNA reads.

#### 1.i. CONFIGURATIONS ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module(s) version:** `FastQC/0.12.1-Java-17`, `MultiQC/1.28-foss-2024a`<br>
**Input files:** Illumina DNA reads source files from project raw data directory,  
`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_illumina_R*.fastq.gz`<br>
**Relevant parameters:**  FastQC: `--threads 2` for parallel processing using 2 cores<br>
**Output files:**  
Individual FastQC reports: 
```
~/genome-analysis-1MB462/fastqc/
├── *.html
└── *.zip
```
Aggregated MultiQC report: 
```
~/genome-analysis-1MB462/multiqc/
└── multiqc_report.html
```

#### 1.ii. RNA READS SPECIFIC CONFIGURATIONS ####
**Input files:** raw Illumina RNA reads from the project source data directory,<br>
`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/transcriptomic_data/*_f*.fq.gz`<br>
**Output files:** _(same file structure as for DNA reads)_

### 2. Reads Trimming ###
After the initial quality assessment using **FastQC**, **Trimmomatic** was ran on the raw Illumina reads in order to remove adapter, trim low-quality regions in reads and crop the end and starts regions of reads whenever the quality was low.

Paired-end reads were processed simultaneously to preserve the alignment information.

#### 2.i Configurations ####
**Software environment:** UPPMAX (Pelle cluster)  
**Module used:** Trimmomatic/0.39-Java-17  
**Relevant parameters:**
- `PE`: paired-end mode
- `-threads 4` : parallel processing with 4 CPU cores
- `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10`: removes adapter
- `LEADING:3` : removes low-quality bases from start (quality < 3)
- `TRAILING:3` : removes low-quality bases from end (quality < 3)
- `SLIDINGWINDOW:4:15` : trims when average quality in 4-base window is < 15
- `MINLEN:36` : discards reads shorter than 36 bp after trimming  

**Input files:** raw Illumina RNA reads from the project source data directory,<br>`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_illumina_R1.fastq.gz`, `/chr3_illumina_R2.fastq.gz`  
**Output files:** trimmed Illumina DNA reads (both paired and unpaired) ready to be used in the subsequent analysis.
```
~/genome-analysis-1MB462/trimmed/
├── R1_paired.fastq.gz
├── R1_unpaired.fastq.gz
├── R2_paired.fastq.gz
└── R2_unpaired.fastq.gz
```

> [!NOTE]
> The Illumina DNA reads were first to go through the quality control, trimming and the quality re-assessment post-trimming. The quality was initially very high () and did not improve dramatically after trimming (more information in the results section). <br>
>RNA reads having a similar starting quality, it was decided to not trimmed them and use the raw Illumina reads for the subsequent analysis.

### 3. Post-Trimming Quality Control ###
A quality control was performed on trimmed Illumina DNA reads was done again post trimming with the same settings as initially. Only the input files changed (the output files architecture stayed the same).

#### 3.i Configurations ####
**Input files:**<br> trimmed Illumina DNA reads (both paired and unpaired) `~/genome-analysis-1MB462/trimmed/*_f*.fq.gz`<br>`

----
## B. Genome Assembly ## 

### de novo Assembly ###
De novo genome assembly of chromosome 3 is performed using Nanopore long reads and the assembler Canu, producing an initial draft assembly.

< incomplete section :o >

#### Configurations ####
**Software environment:**<br>
**Module version:** <br>
**Input files:**<br>
**Output files:**<br>
**Relevant parameters:**<br>

### Mapping of Illumina reads ###
Illumina DNA reads, previously trimmed during preprocessing, are mapped to the draft assembly using BWA to identify sequencing errors.

< incomplete section :o >

### Assembly polishing ###
Assembly polishing is carried out with Pilon, using the mapped Illumina reads to improve base‑level accuracy.

< incomplete section :o >

### Assembly QC with QUAST ###
The quality of the polished assembly is evaluated using QUAST, providing assembly statistics such as contiguity and length distribution.

< incomplete section :o >

### Assembly QC with Merqury ###
**Extra analysis #1**: Addittional base-level assembly accuracy will be evaluated using Merqury, providing k-mers based metrics of the assembly quality.

< incomplete section :o >

----
## Mapping and Genome Annotation ##
### Mapping of RNA reads ###
Illumina RNA‑seq reads are mapped to the polished genome assembly using HISAT2.

< incomplete section :o >

### Structural annotation ###
Structural annotation of the genome is performed based on RNA‑seq evidence, enabling the identification of gene models, using BRAKER3.

< incomplete section :o >

### Functional annotation ###

searching for conserved single‑copy orthologs.
Functional annotation is performed using EggNOG-mapper, assigning putative functions to predicted genes based on orthology.

< incomplete section :o >

### Assembly completeness ###
Assembly completeness is assessed using BUSCO, by searching for conserved single‑copy orthologs.

< incomplete section :o >

----
## Pattern of Gene Expression ##
### RNA Reads count ###
Read counting for annotated protein‑coding genes is performed using featureCounts.

< incomplete section :o >

### Differential Gene Expression ###
Differential gene expression analysis is conducted using DESeq2, allowing the identification of genes with significant expression differences between conditions.

< incomplete section :o >

----
## Extra Analysis - Transposable Elements ##
### de Novo TEs Mapping ###

De novo identification and annotation of repetitive elements on Chr03 are performed using RepeatModeler to generate a custom repeat library, followed by RepeatMasker to annotate and soft‑mask repetitive regions in the assembly.

Transposable element composition of Chr03 is summarised based on the the contribution of different transposable element classes to chromosome 3 using RepeatMasker annotation from the de novo identificiation step. These results are then compared qualitatively with genome‑wide repeat proportions reported by Zhou et al. (2023).

< incomplete section :o >

### Differential TEs Expression ###
Differential transposable elements expression is conducted using DESeq2, to identify TE with significant expression differences between conditions.

< incomplete section :o >
