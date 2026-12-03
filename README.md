# Comparative analysis of ERV domain conservation and gene overlap in human and mouse
 
This repository contains the code and bibliography used for the poster *"Comparative analysis of ERV domain conservation and gene overlap in human and mouse"*, presented at the XIV Jornada de Bioinformàtica i Genòmica organised by the Societat Catalana de Biologia (SCB) in December 2026.

The project was carried out at the Centre Nacional d'Anàlisi Genòmica (CNAG) as part of the HERVarium project (https://hervarium.cnag.eu).

## Overview

Although most endogenous retroviruses (ERVs) have undergone extensive sequence decay, some loci retain well-preserved retroviral protein domains or overlap substantially with annotated genes. Comparing these features between humans and mice may help clarify differences between their ERV repertoires and their relevance to disease research. Here, using protein-domain annotations from human and mouse ERV loci, we identified loci retaining at least 90% HMM coverage for each of five core retroviral domains (GAG, AP, RT, RNaseH and INT). The number of these complete insertions was compared between species, and the ERV families that maintain complete insertions were determined. Lastly, the human and mouse annotated genes that had at least 80% of their gene bodies overlapped by ERVs were studied.

## Project structure

```
Poster/
├── data/
│   ├── ERV_mouse_internal.bed
│   ├── ERV_mouse_loci_annotated_domain.tsv
│   ├── gencode.v48.primary_assembly.annotation.zip
│   ├── gencode.vM39.primary_assembly.annotation.zip
│   ├── HERV_internal_v5.bed
│   └── HERV_loci_annotated_domains.tsv
├── figures/
│   ├── full_length_barplot_combined.pdf / .png
│   ├── full_length_by_subfamily_top5_percent_horizontal.pdf / .png
│   └── gene_class_alluvial_gene_body.pdf / .png
├──bibliography.pdf 
└── Final code.Rmd
```

## Input data

The analysis uses six files. The four ERV files must be placed in `data/` and the two gene annotations in `annotations/`:

| File | Content |
|---|---|
| `data/HERV_internal_v5.bed` | Internal regions of human ERV loci |
| `data/ERV_mouse_internal.bed` | Internal regions of mouse ERV loci |
| `data/HERV_loci_annotated_domains.tsv` | Protein-domain hits in human ERV loci |
| `data/ERV_mouse_loci_annotated_domain.tsv` | Protein-domain hits in mouse ERV loci |
| `annotations/gencode.v48.primary_assembly.annotation.zip` | GENCODE v48 gene annotation of the human genome (GTF, zipped) |
| `annotations/gencode.vM39.primary_assembly.annotation.zip` | GENCODE vM39 gene annotation of the mouse genome (GTF, zipped) |

* Human annotation used:  https://zenodo.org/records/17662456/files/HERV_loci_annotated_domains_v5.tsv?download=1
* Mouse annotation used: https://zenodo.org/records/17752474/files/ERV_mouse_loci_annotated_domain.tsv?download=1
* Human gene annotation (GENCODE v48): https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_48/gencode.v48.primary_assembly.annotation.gtf.gz
* Mouse gene annotation (GENCODE vM39): https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M39/gencode.vM39.primary_assembly.annotation.gtf.gz

The GENCODE files are distributed as `.gtf.gz`; the code reads them as `.zip` files (one GTF file inside each zip).

## Requirements

- R version 4.6.1
- R packages used by `Final code.Rmd`:
  - `data.table` (1.18.6.1): read, reshape and join the tables, and find overlaps between intervals
  - `ggplot2` (4.0.3): make the plots
  - `patchwork` (1.3.2): arrange the panels of the full-length barplot
  - `scales` (1.4.0): format numbers and percentages
  - `ragg` (1.5.2): save the PNG figures
  - `rmarkdown` (2.32) and `knitr` (1.52): knit the Rmd

## Bibliography
* ¹  Montserrat-Ayuso, T., Pujol, A., & Esteve-Codina, A. (2026). A comprehensive annotation of conserved protein domains in human endogenous retroviruses. NAR Genomics And Bioinformatics, 8(1), lqag013. https://doi.org/10.1093/nargab/lqag013. 
* ² Griffiths, D. J. (2001). Endogenous retroviruses in the human genome sequence. Genome Biology, 2(6), reviews1017.1. https://doi.org/10.1186/gb-2001-2-6-reviews1017. 
* ³  Contreras-Galindo, R., Kaplan, M. H., Dube, D., Gonzalez-Hernandez, M. J., Chan, S., Meng, F., Dai, M., Omenn, G. S., Gitlin, S. D., & Markovitz, D. M. (2015). Human Endogenous Retrovirus Type K (HERV-K) Particles Package and Transmit HERV-K–Related Sequences. Journal Of Virology, 89(14), 7187-7201. https://doi.org/10.1128/jvi.00544-15
* ⁴   Stocking C, Kozak CA. Murine endogenous retroviruses. Cell Mol Life Sci. 2008 Nov;65(21):3383-98. doi: 10.1007/s00018-008-8497-0. 
* ⁵  Sharif, J., Shinkai, Y., & Koseki, H. (2013). Is there a role for endogenous retroviruses to mediate long-term adaptive phenotypic response upon environmental inputs? Philosophical Transactions Of The Royal Society B Biological Sciences, 368(1609), 20110340. https://doi.org/10.1098/rstb.2011.0340 
* ⁶ Campos-Sánchez, R., Cremona, M. A., Pini, A., Chiaromonte, F., & Makova, K. D. (2016). Integration and Fixation Preferences of Human and Mouse Endogenous Retroviruses Uncovered with Functional Data Analysis. PLoS Computational Biology, 12(6), e1004956. https://doi.org/10.1371/journal.pcbi.1004956 
* ⁷ Grandi, N., & Tramontano, E. (2018). Human endogenous retroviruses are ancient acquired elements still shaping innate immune responses. Frontiers In Immunology, 9, 2039. https://doi.org/10.3389/fimmu.2018.02039. 


## Authors
Maitane Ostolaza Etxebeste<sup>1,5</sup>, Sanu Maya Montalbán Ferrer<sup>1,5</sup>, Aurora Pujol<sup>2,3,4</sup>, Anna Esteve Codina<sup>5,6</sup> & Tomàs Montserrat Ayuso<sup>1,5,6</sup>

* <sup>1</sup> Universitat de Vic – Universitat Central de Catalunya (UVic-UCC), C. de la Laura, 13, 08500 Vic, Spain
* <sup>2</sup> Neurometabolic Diseases Laboratory, Bellvitge Biomedical Research Institute (IDIBELL), Barcelona, Spain
* <sup>3</sup> Centre for Biomedical Research on Rare Diseases (CIBERER), Instituto de Salud Carlos III, Madrid, Spain
* <sup>4</sup> Catalan Institution of Research and Advanced Studies (ICREA), Barcelona, Spain
* <sup>5</sup> Centre Nacional d'Anàlisi Genòmica (CNAG), 08028 Barcelona, Spain
* <sup>6</sup> Universitat de Barcelona (UB), Barcelona, Spain
