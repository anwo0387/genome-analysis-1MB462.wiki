# Methods #
----
## A. Data Preprocessing ##

### 1. Reads Quality Control ###
Quality control of the Illumina DNA and RNA reads was performed using **FastQC** to detect potential issues in downstream analyses. It evaluates read-level sequencing quality, including base quality scores, GC content, and sequence duplication levels. <br>
An aggregated overview of quality metrics across all samples was generated with **MultiQC** for both RNA and DNA reads.

#### 1.i. CONFIGURATIONS ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module(s) version:** `FastQC/0.12.1-Java-17`, `MultiQC/1.28-foss-2024a`<br>
**Input file(s):** Illumina DNA reads source files from project raw data directory,  
`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_illumina_R*.fastq.gz`<br>
**Relevant parameters:**  FastQC: `--threads 2` for parallel processing using 2 cores<br>
(_default parameters were otherwise used_)<br>
**Output file(s):**  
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
Same paramaters as the DNA reads, only the input files changed (the output files structure remained the same).
**Input file(s):** raw Illumina RNA reads from the project source data directory,<br>
`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/transcriptomic_data/*_f*.fq.gz`<br>

### 2. Reads Trimming ###
After the initial quality assessment using **FastQC**, **Trimmomatic** was ran on the raw Illumina reads in order to remove adapter, trim low-quality regions in reads and crop the end and starts regions of reads whenever the quality was low.

Paired-end reads were processed simultaneously to preserve the alignment information.

#### 2.i Configurations ####
**Software environment:** UPPMAX (Pelle cluster)  
**Module(s) used:** Trimmomatic/0.39-Java-17  
**Relevant parameters:**
- `PE`: paired-end mode
- `-threads 4` : parallel processing with 4 CPU cores
- `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10`: removes adapter
- `LEADING:3` : removes low-quality bases from start (quality < 3)
- `TRAILING:3` : removes low-quality bases from end (quality < 3)
- `SLIDINGWINDOW:4:15` : trims when average quality in 4-base window is < 15
- `MINLEN:36` : discards reads shorter than 36 bp after trimming  

(_default parameters were otherwise used_)<br>
**Input file(s):** raw Illumina RNA reads from the project source data directory,<br>`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_illumina_R1.fastq.gz`, `/chr3_illumina_R2.fastq.gz`  
**Output file(s):** trimmed Illumina DNA reads (both paired and unpaired) ready to be used in the subsequent analysis.
```
~/genome-analysis-1MB462/trimmed/
├── R1_paired.fastq.gz
├── R1_unpaired.fastq.gz
├── R2_paired.fastq.gz
└── R2_unpaired.fastq.gz
```

> [!NOTE]
> The Illumina DNA reads were first to go through the quality control, trimming and the quality re-assessment post-trimming. The overall quality was initially high and did not improve dramatically after trimming (). More information in the results section. <br>
>RNA reads having a similar starting quality, it was decided to not trimmed them and use the raw Illumina reads for the subsequent analysis.

### 3. Post-Trimming Quality Control ###
A quality control was performed on trimmed Illumina DNA reads was done again post trimming with the same settings as initially. Only the input files changed (the output files architecture stayed the same).

#### 3.i Configurations ####
**Input file(s):**<br> trimmed Illumina DNA reads (both paired and unpaired) `~/genome-analysis-1MB462/trimmed/*_f*.fq.gz`

----
## B. Genome Assembly ## 

### 1. de novo Assembly ###
De novo genome assembly of chromosome 3 was performed using the assembler **Canu** and nanopore long reads for which Canu was specifically developped.<br>
Prior to assembly, reads were processed; sequencing errors were corrected, low quality regions trimmed as part of Canu module. <br>
The final output consists of assembled contigs representing the moss' chromosome 3, intermediate files for reads correction and trimming, and assembly statistics.

#### 1.i. Configurations ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module(s) version:**`canu` and `SAMtools/1.22.1-GCC-13.3.0`<br> 
**Relevant parameters:**
- `genomeSize=16m` : estimated genome size (16 Mb)
- `-nanopore` : specifies Nanopore read input
- `maxThreads=2` : maximum number of threads used across stages
- `corThreads=2` : threads for correction
- `oeaThreads=2` : threads for overlap detection
- `cnsThreads=2` : threads for consensus generation

(_default parameters were otherwise used_)<br>
**Input file(s):** Nanopore reads from the project source data directory,<br>`/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_clean_nanopore.fq.gz`<br>
**Output file(s):**<br>
Key output files
```
~/genome-analysis-1MB462/canu/
├── canu_njaponicum_chr3.contigs.fasta : final assembled contigs (used in subsequent analyses)
├── canu_njaponicum_chr3.correctedReads.fasta.gz : error-corrected reads
├── canu_njaponicum_chr3.trimmedReads.fasta.gz : trimmed reads used for assembly
└── canu_njaponicum_chr3.report : assembly summary statistics
```
### 2. Mapping of Illumina reads ###
Short, high-quality Illumina DNA reads (untrimmed) were aligned to the draft _Canu-assembled_ chromosome 3 using **BWA**. This step aimed to detect and correct sequencing errors, such as mismatches and small insertions or deletions (indels), thereby improving the overall accuracy of the chr3 assembly.

#### 2.i. Configurations ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module(s) version:** `BWA/0.7.19-GCCcore-13.3.0`, `SAMtools/1.22.1-GCC-13.3.0`<br> 
**Relevant parameters:** _default parameters were used_ <br>
**Input file(s):**
- Assembly (Nanopore, Canu); `REF=${WORKDIR}/canu/canu_njaponicum_chr3.contigs.fasta`
- Untrimmed Illummina Reads; `READS_DIR=/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/genomics_chr3_data/chr3_illumina_R1.fastq.gz`, `chr3_illumina_R1.fastq.gz`<br>

**Output file(s):**
```
~/genome-analysis-1MB462/bwa/
├── chr3.sorted.bam : sorted BAM files with aligned reads
└── chr3.sorted.bam.bai : BAM index file
```
### 3. Assembly polishing ###
The polishing of the _BWA_ assembly was carried out with **Pilon**, using the Illumina reads mapped with BAM to improve base‑level accuracy of chr3 assembly. This step resulted in the generation of an updated chr3 assembly with improved base-call and base accuracy (along with detected variants and a summary of changes).

#### 3.i. Configurations ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** `Pilon/1.24-Java-17`,`SAMtools/1.22-GCC-13.3.0`<br>
**Relevant parameters:**_ default parameters were used_ <br>
**Input files:** 
- Reference: `~/genome-analysis-1MB462/canu/canu_njaponicum_chr3.contigs.fasta`
- BAM: `~/genome-analysis-1MB462/bwa/chr3.sorted.bam`

**Output files:**
```
~/genome-analysis-1MB462/pilon/
├── chr3_pilon_round1.fasta : Polished assembly
├── chr3_pilon_round1.vcf: Detected variants
└── chr3_pilon_round1.changes: Summary of all corrections made
```

### 4. Assembly QC with QUAST ###
The quality of the polished assembly was evaluated using **QUAST**. The polished assembly was compared to the _Canu_ assembly to assess if the processing after Canu improved the quality and completeness of the assembly. Multiple statistics were generated to support this; contig length, GC content, N50,...

#### 4.i Configurations ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** `QUAST/5.3.0-gfbf-2024a`<br>
**Relevant parameters:**_default parameters were used_ <br>
**Input files:** 
- _Canu_ Assembly: `~/genome-analysis-1MB462/canu/canu_njaponicum_chr3.contigs.fasta`
- _Pilon_ Assembly:`~/genome-analysis-1MB462/pilon/chr3_pilon_round1.fasta`

**Output files:**
```
~/genome-analysis-1MB462/quast/
├── report.html: Interactive summary report
├── report.txt: Text summary of assembly metrics
├── report.tsv: Tabular summary of metrics
├── contigs_reports/: Per-contig statistics
└── icarus.html: Visualization of assembly structure
```

### Assembly QC with Merqury ###
**Extra analysis #1**: <br>
Addittional base-level assembly accuracy will be evaluated using Merqury, providing k-mers based metrics of the assembly quality.

----
## C. Mapping and Genome Annotation ##
### 1. Mapping of RNA reads ###
Illumina RNA‑seq reads were aligned to the polished genome assembly (generated by **Pilon**) using **HISAT2** through 2 steps (and 2 slurm jobs). First, it generated an index of the chromosome 3 assembly. Second, RNA reads, both forward (R1) and reverse (R2), were aligned in paired-end mode to this indexed reference. <br>
2 alignment strategies were applied. First, reads from all samples were aligned to the same reference, and the resulting alignments were merged, and used for downstream tool such as **BRAKER3**. Second, each sample was aligned independently, with parallel processing and per-sample quality control.<br>
All output SAM files were then converted by **SAMtools** into sorted and indexed BAM files, used for downstream analyses, representing the genomic alignment of RNA-seq reads. 

#### 1.i Configurations - Chr3 Indexing ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** `HISAT2/2.2.1-gompi-2024a`, `SAMtools/1.22-GCC-13.3.0`<br>
**Relevant parameters:**_default parameters were used_ <br>
**Input files:** Reference genome:`chr3_pilon_round1.fasta`<br>
**Output files:** HISAT2 index files (e.g., `chr3.1.ht2`, `chr3.2.ht2`)

#### 1.ii Configurations - RNA reads alignment ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** `HISAT2/2.2.1-gompi-2024a`, `SAMtools/1.22-GCC-13.3.0`<br>
**Relevant parameters:** `-dta`: Downstream Transcriptome Assembly. Adapted to transcriptome assembly and gene annotatation workflows as it reports longer and more consistent alignments suited for transcriptomic analyses.<br>
(_default parameters were otherwise used_)<br>
**Input files:** 
- HISAT2 index from Chr3 Indexing `~/genome-analysis-1MB462/hisat2/index_chr3/chr3`, 
- RNA-seq reads (paired-end) from project raw `data directory ~/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/transcriptomic_data/*.fq.gz`<br>

**Output files:**<br>
Aligned reads (sorted BAM) : 1 combined alignement file and alignements per sample :
```
~/genome-analysis-1MB462/hisat2/aligned
├── chr3_Aligned.sortedByCoord.out.bam 
├── Control_*.sorted.bam
└── Heat_treated_42_12h_*.sorted.bam
```
Indexed BAM:
```
~/genome-analysis-1MB462/hisat2/aligned
├── chr3_Aligned.sortedByCoord.out.bam.bai
├── Control_*.sorted.bam.bai
└── Heat_treated_42_12h_*.sorted.bam.bai
```

### 2. Structural annotation ###
Structural annotation of the genome is performed based on RNA‑seq evidence, enabling the identification of gene models, using `RepeatModeler`, `RepeatMasking`, and `BRAKER3`.<br>
The structural annotation is divided into 3 steps (and three slurm jobs):
1. Assembly preparation with `RepeatModeler`
- small contigs (<50 kb) were removed
- produced a custom _de novo_ repeat library.
2. Softmasking with `RepeatMasker`
- produced a softmask version of the chromosome 3 assembly where the sequence was preserved but repetitive regions were masked using the repeat library from step 1 (this is what soft-masking means).
3. Structural annotation with `BRAKER3`
- sources for the genomic features identification: _Niphotrichum japonicum_ RNA-seq reads and _Physcomitrium patens_ proteins as protein evidence for gene prediction from _Ceratodon purpureus_
- produced an annotated chromosome 3 assembly based on the softmask assembly generated by RepeatMasker and the protein evidences from RNA-seq reads and _P. patens_ proteins.

#### 2.i Configurations - RepeatModeler ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** `RepeatModeler/2.0.7`<br>
**Relevant parameters:** <br>
- MINLEN: 50000, minimum length of contigs

(_default parameters were otherwise used_)<br>
**Input files:** 
- Polished chromosome 3 assembly, `~/genome-analysis-1MB462/pilon/chr3_pilon_round1.fasta`

**Output files:** _de novo_ repeat library and filtered chromosome 3 assembly
```
~/genome-analysis-1MB462/repeatmasking/
├── Njap_db-families.fa
└── assembly.min50000.fa
```

#### 2.ii Configurations - RepeatMasker ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** `RepeatMasker/4.2.1`<br>
**Relevant parameters:** 
- `-xsmall`: soft masking; preserve sequence but mask repeats.
- `-lib`: custom repeat library from RepeatModeler (`Njap_db-families.fa`)

(_default parameters were otherwise used_)<br>
**Input files:** 
- Filtered chromosome 3 assembly from **RepeatModeler**, `~/genome-analysis-1MB462/repeatmasking/assembly.min50000.fa`
- _de novo_ repeat library from **RepeatModeler**, `~/genome-analysis-1MB462/repeatmasking/Njap_db-families.fa`

**Output files:** among others; chr3 assembly with masked repeats, annotation of repeat hits, summary statistics,...
```
~/genome-analysis-1MB462/repeatmasking/
├── assembly.min50000.softmasked.fa
├── assembly.min50000.fa.out
└── assembly.min50000.fa.tbl
```

#### 2.iii Configurations - BRAKER3 ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Execution method:** `Singularity` container (braker3.sif)
Singularity configuration files:

```
singularity exec \
-B /gorilla/home/USER:/gorilla/home/USER \
/crex/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/braker3.sif \
cp -r /opt/Augustus/config/. /gorilla/home/USER/bin/augustus_config/
```

**Relevant parameters:**
- `export AUGUSTUS_CONFIG_PATH=/home/anwo0387/genome-analysis-1MB462/bin/augustus_config`
- `--genome:` soft-masked genome assembly
- `--bam:` merged RNA‑seq alignments (HISAT2) used as transcriptional evidence
- `--prot_seq`: protein sequences used as homology evidence (_P. patens_)
- `--softmasking`: ensures repeats are ignored during prediction
- `--species=Niphotrichum_japonicum`: specifies training species name

(_default parameters were otherwise used_)<br>
**Input files:** 
- Soft masked chr3 assembly, `~/genome-analysis-1MB462/repeatmasking/assembly.min50000.softmasked.fa`
- As main evidence, species-specific RNA-seq reads, `~/genome-analysis-1MB462/hisat2/aligned/chr3_Aligned.sortedByCoord.out.bam`
- Protein evidence: UniProt reference proteome of _Physcomitrium patens_, using one canonical protein sequence per gene to avoid isoform redundanc
```
wget -O Physcomitrium_patens_one_protein_per_gene.fasta \
"https://rest.uniprot.org/uniprotkb/stream?query=proteome:UP000006727&format=fasta&includeIsoform=false"
```
**Output files:** in order; gene annotation, hints gene predictions, ad initio predictions, evidence hints from RNA/proteins, predicted protein sequences
```
~/genome-analysis-1MB462/braker3/Njaponicum/
├── braker.gtf
├── augustus.hints.gtf
├── augustus.ab_initio.gtf
├── hintsfile.gff
└── proteins.fa
```

### Functional annotation ###

searching for conserved single‑copy orthologs.
Functional annotation is performed using EggNOG-mapper, assigning putative functions to predicted genes based on orthology.

< incomplete section :o >
#### 1.i Configurations ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** ``<br>
**Relevant parameters:** <br>
**Input files:** 
```
```
**Output files:**
```
```

### Assembly completeness ###
The completeness of the predicted gene set was assessed using **BUSCO** (_Benchmarking Universal Single-Copy Orthologs_). This tool evaluated gene annotation by searching for highly conserved, single‑copy orthologs in a given lineage.

BUSCO analysis was done usings the *embryophyta_odb10* lineage dataset, which contains conserved orthologous genes expected in land plants. The results were summarized as proportions of complete (fully recovered), fragmented and missing genes, allowing to estimate the overall quality and completeness of the gene annotation.

#### 1.i Configurations ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** `BUSCO/5.8.2`<br>
**Relevant parameters:** `-l` = `LINEAGE=embryophyta_odb10`, `-m = protein` to evaluate the predicted protein sequences <br>
(_default parameters were otherwise used_)<br>
**Input files:** predicted protein sequences by BRAKER3 `~/genome-analysis-1MB462//braker3/Njaponicum/Augustus/augustus.hints.aa`<br>
**Output files: ** summary and detailed completeness scores<br>
```
~/genome-analysis-1MB462/busco/braker3_chr3/
├── short_summary.txt         # Summary of completeness scores
└──  full_table.tsv            # Detailed gene-level BUSCO results
```

----
## D. Pattern of Gene Expression ##
### 1. RNA Reads count ###
The expression levels of genes annotated with BRAKER3 were quantified using **featureCounts** (Subread package). RNA reads previoulsy aligned by **HISAT2** to the chromosome 3 were assigned by **featureCounts** to exons based on gene annotations generated by **BRAKER3**.
Only properly aligned paired reads were considered.<br>
Resulting of this was a gene-level read count matrix allowing to quantify the number of RNA fragments mapping to annotated genes for all 6 RNA-seq samples (3 controls and 3 treatments).

#### 1.i Configurations ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** `Subread/2.1.1-GCC-13.3.0`<br>
**Relevant parameters:**
- `-T 8`: 8 threads
- `-p`: count fragments ↔ paired-end reads
- `-B`: both reads in a pair must be properly aligned
- `-C`: chimeric fragments are excluded
- `-t exon`: count reads overlapping exons
- `-g gene_id`: group counts by gene ID

**Input files:** 
- Gene annotation (from BRAKER3): `~/genome-analysis-1MB462/braker3/Njaponicum/braker.gtf`
- RNA-seq alignments (HISAT2): `~/genome-analysis-1MB462/hisat2/aligned/*.sorted.bam`

**Output files:** Gene level read counts, i.e., an expression matrix: `~/genome-analysis-1MB462/counts/counts.txt`

### 2. Differential Gene Expression ###
Differential gene expression analysis is conducted using **DESeq2**, allowing the identification of genes with significant expression differences between experimental conditions (_control_ and _heat_).<br>
The DESeq() function was applied to the gene expression matrix to normalise the read counts, estimate variability, and statistically test what genes (if any) were expressed differently between conditions. <br>
For each gene the average expression level, magnitude of change in expression (expressed as log 2 fold change), the raw p-value, and p-value adjusted for multitesting were calculated. 

#### 2.i Configurations ####
**Software environment:** UPPMAX (Pelle cluster)<br>
**Module version:** `DESeq2` R package (R code)<br>
**Relevant parameters:**
- condition `levels`: `control` (reference), `heat`
- `design`: `~ condition`
- reads with <10 counts were removed

**Input files:** 
- `counts_file`: `~/genome-analysis-1MB462/counts/counts.txt`, read count matrix, output from **featureCounts**
- `sample_file`: `~/genome-analysis-1MB462/counts/sample_table.txt`, metadata file describing how samples are grouped by condition

**Output files:** Differential expression result (.csv) and DESeq2 dataset object (.rds)
```
~/genome-analysis-1MB462/counts/
├── deseq2_results.csv
└──  deseq2_dds.rds
```

----
## E. Extra Analysis - Transposable Elements ##
### 1. de Novo TEs Mapping ###

De novo identification and annotation of repetitive elements on Chr03 are performed using RepeatModeler to generate a custom repeat library, followed by RepeatMasker to annotate and soft‑mask repetitive regions in the assembly.

Transposable element composition of Chr03 is summarised based on the the contribution of different transposable element classes to chromosome 3 using RepeatMasker annotation from the de novo identificiation step. These results are then compared qualitatively with genome‑wide repeat proportions reported by Zhou et al. (2023).

< incomplete section :o >

### 2. Differential TEs Expression ###
Differential transposable elements expression is conducted using DESeq2, to identify TE with significant expression differences between conditions.

< incomplete section :o >
