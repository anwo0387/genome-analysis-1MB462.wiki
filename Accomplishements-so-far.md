## 🧬 Analysis Pipeline

### 1. Data Processing
| Step | Task <img width=200/> | Status | Notes <img width=160/> |
|------|------|--------|-------|
| 1A | Pre-trimming QC (RNA, DNA) | ✅ Complete | |
| 1B | Post-trimming QC (RNA, DNA) | ✅ Complete | RNA not trimmed |
| 1C | Trimming (DNA) | ✅ Complete | No extravagant improvement |
| 1D | Trimming (RNA) | ❌ Cancelled | Alignment rate already ≥90% |

---

### 2. Genome Assembly
| Step | Task <img width=200/> | Status | Notes <img width=160/> |
|------|------|--------|-------|
| 2A | Chr 3 assembly (Canu) | ✅ Complete | |
| 2B | Illumina read mapping | ✅ Complete | done with untrimmed reads |

---

### 3. Assembly Polishing
| Step | Task <img width=200/> | Status | Notes <img width=160/> |
|------| --------------- |--------|-------|
| 3A | Pilon polishing | ✅ Complete | |
| 3B | QUAST evaluation | ✅ Complete | |

---

### 4. Genome Annotation and Differential Expression
| Step | Task <img width=200/> | Status | Notes <img width=160/> |
|------|------|--------|-------|
| 4A | RNA-seq mapping | ✅ Complete | STAR failed, switched to HISAT2 |
| 5A | BRAKER3 structural annotation | ✅ Complete | done on controls reads as 1 sample |
| 5B | BUSCO assembly completeness | ✅ Complete | |
| 6A | EggNOG functionnal annotation | ✅ Complete | |
| 7A | featureCounts for read mapping and count | ✅ Complete  | |
| 7B | DESeq2 Diff. expression analysis | ✅ Complete  | |

---

### 5. Extra Analysis

> EDIT 4MAY: Introduction of extra analysis

| Step | Task <img width=200/> | Status | Notes <img width=160/> |
|------|------|--------|-------|
| 8A | MERKURY evaluation | 🔄 In Progress |  |
| 9A | RepeatModeler TE identification | 📀 Not Started |  |
| 9B | RepeatMasker TE annotation | ❌ Blocked |  |  
| 10A | DESeq2 Diff. TE expression analysis | ❌ Blocked |  |

---

## 📊 Status Legend
- ✅ Complete  
- 🔄 In Progress  
- ⏳ Planned  
- ❌ Blocked
- 📀 Not Started 
