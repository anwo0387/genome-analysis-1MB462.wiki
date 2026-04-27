## 🧬 Analysis Pipeline

### 1. Data Processing
| Step | Task | Status | Notes |
|------|------|--------|-------|
| 1A | Pre-trimming QC (RNA, DNA) | ✅ Complete | |
| 1B | Post-trimming QC (RNA, DNA) | 🔄 In Progress | |
| 1C | Trimming (RNA) | 📀 Not Started | |
| 1D | Trimming (DNA) | 🔄 In Progress | |

---

### 2. Genome Assembly
| Step | Task | Status | Notes |
|------|------|--------|-------|
| 2A | Chr 3 assembly (Canu) | ✅ Complete | |
| 2B | Illumina read mapping | ❌ Blocked | Waiting for QC |

---

### 3. Assembly Polishing
| Step | Task | Status | Notes |
|------|------|--------|-------|
| 3A | Pilon polishing | ❌ Blocked | |
| 3B | QUAST evaluation | ❌ Blocked | Waiting for assembly |

---

### 4. Genome Annotation and Differential Expression
| Step | Task | Status | Notes |
|------|------|--------|-------|
| 4A | RNA-seq mapping | ❌ Blocked | |
| 5A | BRAKER3 structural annotation | ❌ Blocked | |
| 5B | BUSCO assembly completeness | ❌ Blocked | |
| 6A | EggNOG functionnal annotation | ❌ Blocked | |
| 7A | HTSeq Read counts | ❌ Blocked | |
| 7B | DESeq2 Differential expression analysis | ❌ Blocked | |

---

## 📊 Status Legend
- ✅ Complete  
- 🔄 In Progress  
- ⏳ Planned  
- ❌ Blocked
- 📀 Not Started 
