
### Analysis
| Analysis | Steps | Status | Comments |
|:-----------|:-----------|:-----------|:-----------|
| **1. Data Processing**<br> &nbsp;*quality control* | ▢ A. Pre-trimming<br>&nbsp;&nbsp;• RNA,DNA <br>▢ B. Post-trimming<br>&nbsp;&nbsp;• RNA,DNA | 🪸 Not Started | / |
| **1'. Data Processing**<br> &nbsp;*trimming* | ▢ A. RNA<br>▢ B. DNA | 🪸 Not Started | / |
| **2. Genome Assembly** | ▣ Assembly of Chr 3 with Canu <br>▢ Mapping of Illumina Reads | 🔄 In Progress | *Waiting for QC on Illumina reads* |
| **3. Assembly Polishing** | ▢ A. Pilon with Illumina Reads <br>▢ B. Quality evaluation with QUAST | 🪸 Not Started | *Waiting for the Genome Assembly* |
| &nbsp;&nbsp; |  |  |  |
| **4. Read Mapping** | ▢ RNA-seq to genome assembly | 🪸 Not Started | / |
| **5. Structural Annotation** | ▢ A. BRAKER3 with RNA-seq <br>▢ B. BUSCO for completeness | 🪸 Not Started | / |
| **6. Functional Annotation** | ▢ EggNOG-mapper | 🪸 Not Started | / |
| &nbsp;&nbsp; |  |  |  |
| **7. Gene Expression Analysis** | ▢ A. Reads count with HTSeq <br>▢ B. Differential Expression with DESeq2 | 🪸 Not Started |  |

#### Status
- ▢▣
- ✅ Complete
- 🔄 In Progress
- ⏳ Planned
- 🐠 In the queue
- 🪸 Not Started
- ❌ Failed
