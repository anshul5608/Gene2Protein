# Gene2Protein Analysis — ACTA1

**Student ID:** 24114074  
**Name:** RATHOD ANSHUL RAM  
**Gene:** ACTA1  
**Ensembl Gene ID:** ENSG00000143632  
**Tissue:** Muscle  
**Function:** Forms muscle fibers  

---

## Overview

This project extracts transcript and protein information for the **ACTA1** gene using the `ensembldb` and `AnnotationHub` R/Bioconductor packages, and maps each protein back to its genomic coordinates.

ACTA1 encodes **alpha-skeletal muscle actin**, the main structural protein of the thin filament in skeletal muscle sarcomeres. It is essential for muscle contraction. Mutations cause nemaline myopathy (NEM3).

---

## Genomic Location (hg38)

| Field | Value |
|---|---|
| Chromosome | chr1 |
| Start | 229,566,305 |
| End | 229,570,147 |
| Strand | minus (−) |
| Cytoband | 1q42.13 |

---

## Files

| File | Description |
|---|---|
| `ACTA1_gene2protein.ipynb` | Main R notebook with all analysis steps |
| `transcripts.tsv` | All transcripts for ACTA1 with biotype and coordinates |
| `proteins.tsv` | Protein-coding transcripts with protein IDs and sequences |
| `protein_maps/ENSP00000242989_map.tsv` | Genome mapping for canonical protein (375 aa) |
| `protein_maps/ENSP00000380333_map.tsv` | Genome mapping for isoform 2 (331 aa) |
| `igv_view.png` | IGV screenshot of ACTA1 locus (to be generated) |
| `README.md` | This file |

---

## How to Run

1. Open `ACTA1_gene2protein.ipynb` in Jupyter (with R kernel) or RStudio
2. Run all cells in order (Step 1 → Step 10)
3. Open IGV → genome hg38 → navigate to `chr1:229,566,305-229,570,147`
4. Take a screenshot and save as `igv_view.png`

---

## Results Summary

- **Transcripts found:** 5 (2 protein-coding, 3 non-coding)
- **Proteins found:** 2
- **Canonical protein:** ENSP00000242989 — 375 amino acids
- **Isoform 2:** ENSP00000380333 — 331 amino acids
- **Exon blocks (canonical):** 7

---

## Key References

- Nowak KJ et al. (1999). Mutations in the skeletal muscle alpha-actin gene in patients with actin myopathy and nemaline myopathy. *Nature Genetics*, 23, 208–212.
- Ensembl Gene: https://www.ensembl.org/Homo_sapiens/Gene/Summary?g=ENSG00000143632
- UniProt P68133: https://www.uniprot.org/uniprot/P68133
