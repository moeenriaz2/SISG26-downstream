# SISG26 — Module QG3: Analyses Downstream of GWAS

> **Bruce Weir – Summer Institute in Statistical Genetics**  
> Dr. Moeen Riaz · *Slides modified from Dr. Loic Yengo previous SISG course*

Live site → **[moeenriaz2.github.io/SISG26-downstream](https://moeenriaz2.github.io/SISG26-downstream)**

---

## Module Overview

This module covers the full post-GWAS analysis pipeline across three parts:

| Part | Focus | Methods |
|------|-------|---------|
| **Part 1** | Single-Variant Resolution | LD, Clumping, COJO, SuSiE, FINEMAP, DENTIST |
| **Part 2** | Single-Gene Resolution | Positional mapping, MAGMA, SMR, coloc, SuSiE-coloc |
| **Part 3** | Pathway Enrichment | ORA, GSEA, LDSC, S-LDSC, tissue prioritisation |

---

## Files

| File | Description |
|------|-------------|
| `index.html` | Module landing page (GitHub Pages home) |
| `GWAS_Downstream_v3.pptx` | 28-slide lecture deck — all three parts |
| `cojo_theory.html` | COJO formula derivation (6 sections, MathJax) |
| `cojo_practical_main.html` | R practical: Part I (simulation) + Part III (GCTA-COJO) |
| `cojo_practical_advanced.html` | R practical: Parts II, IV, V, VI (manual R + power analysis) |
| `lecture_notes_GWAS_downstream.html` | Instructor notes for all slides (V3 deck + MPE original) |

---

## Hosting on GitHub Pages

1. Make sure all files listed above are in the **root** of this repository
2. Go to **Settings → Pages**
3. Under **Source**, select branch `main`, folder `/ (root)`
4. Click **Save**
5. Your site will be live at `https://moeenriaz2.github.io/SISG26-downstream` within ~60 seconds

All internal links between HTML files work automatically on GitHub Pages.

---

## R Practical Prerequisites

```r
# Required packages
install.packages("MASS")   # mvrnorm() for genotype simulation

# Required external executables (pre-installed on SISG26 server)
# PLINK 1.9  →  exe/plink
# GCTA 1.94.1 →  exe/gcta-1.94.1

# Reproducibility seed
set.seed(20260101)
```

Software tested on: R 4.3.0, PLINK 1.9 (build 20230116), GCTA 1.94.1, macOS 14 ARM + Ubuntu 22.04 x86_64.

---

## Key References

- Yang J et al. Conditional and joint multiple-SNP analysis. *Nat Genet* 2012
- Wang G et al. SuSiE. *JRSS-B* 2020
- Zhu Z et al. SMR/HEIDI. *Nat Genet* 2016
- Giambartolomei C et al. coloc. *PLoS Genet* 2014
- Bulik-Sullivan B et al. LDSC. *Nat Genet* 2015
- Finucane HK et al. Partitioned heritability. *Nat Genet* 2015/2018
- Yengo L et al. Saturated height GWAS. *Nature* 2022
- Claussnitzer M et al. FTO/IRX3. *NEJM* 2015

---

## Credits

- **Dr. Loic Yengo (UQ)** — original SISG course slides; all materials modified from his prior course
- **Prof. David Evans (UQ)** — MR assumptions slides (credited on slides 30–32 of MPE deck)
- **Thornton T & Wu M** — 2017 SISG Lecture 4 (Part 3 pathway enrichment content inspired by their materials)
- **Bulik-Sullivan B** — LDSC online lecture series (credited in Part 3 slides)
- **Mbatchou J & Yengo L** — SISG 2025 QG3 Practical 5 (original practical framework)

---

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use and adapt with attribution.
