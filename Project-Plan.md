## Project Planning
### Aim of the project
_What questions do you want to answer with your research?_

#### Aim of the labs
To get familiar with bioinformatis tools and methods commonly used when analysing sequencing data.
#### Aim of my project
> which paper you are working with

Redo some of the analysis performed in (Zhou et al. 2023) paper and re-evaluate their biological conclusion.

> goals and hypotheses

XXX 

### Analyses
_What type of analyses? And in which order? Which softwares? Are there any time bottlenecks? Can you identify any analyses that will require longer times?_

### Time checkpoints
_Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyse the data?_

### Data
_What types? How much space do you need?_

_What data can I use? What type? (RNA-seq, whole genome seq, shor/long reads...)_
_Bio source?_
_How was is generated? Librairies, adapters, potentials issues..._

### Data structure
- keep metadata
    - from public databases
    - when generating new data files
- organise your working directory
    - keep code, data and analyses separated
    - work with compressed files

## Working with GitHub
>We use GitHub to document and keep track of our analyses and code.
>It is important that you create a GitHub page which is comprehensive, regularly updated and well organised. 

- Project plan
- Section for each analysis (QC, assembly, RNA mapping, etc) with explanation on methods, results and short discussion on it.
- Though, speculations, discussions on the project and overall results
- Daily log

## Evaluation

### Grade 3
- A set of basic methods
- GitHub wiki: this will serve as your ‘report’.
    - the project plan (including specifics about data management),
    - the methods
    - the biological interpretations and conclusions of your results.
    - See “What should you include in your GitHub repository?” for details.
- GitHub code
- 10 min presentation + 5 discussion

### Grade 4, 5
- well structured wiki and presentation
- Additional questions
- Perform extra analyses

## Paper II analysis
### Basic analyses
- Reads preprocessing: trimming + quality check (before and after)
- Genome assembly of Nanopore reads.
- Polish the assembly with Illumina reads.
- Assembly quality assessment with Busco and Quast.
- Structural and functional annotation.
- Differential expression analysis (including different comparisons)

### Extra analyses:
- **Assembly with different parameters or assemblers**
- Assembly evaluation with Merqury.
- Scaffold assembly with HiC data.
- Assemble and annotate the chloroplast genome
- Find unique genes in N. japonicum and DEGs in the Chloroplast genome
- Gene enrichment analysis for unique and/or DEGs in N. japonicum.
- **Plot synteny with a related genome, either based on DNA sequence identity or on
protein position**
- **Identify duplicated genes**
