# Methods #
----
## Data Preprocessing ##

### Reads Quality Control ###
Quality control and trimming of Illumina DNA and RNA reads is performed using FastQC for initial quality assessment, followed by Trimmomatic to remove adapter sequences and low-quality bases. Post‑trimming quality control is conducted to ensure sufficient read quality for downstream analyses. 

< incomplete section :o >

### Reads Trimming ###
< incomplete section :o >

----
## Genome Assembly ##

### de novo Assembly ###
De novo genome assembly of chromosome 3 is performed using Nanopore long reads and the assembler Canu, producing an initial draft assembly.

< incomplete section :o >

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
