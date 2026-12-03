# Comparative analysis of ERV domain conservation and gene overlap in human and mouse

This repository contains the code and bibliography used for the poster *"Comparative analysis of ERV domain conservation and gene overlap in human and mouse"*, presented at the XIV Jornada de Bioinformàtica i Genòmica organised by the Societat Catalana de Biologia (SCB) in December 2026.

The project was carried out at the Centre Nacional d'Anàlisi Genòmica (CNAG) as part of the HERVarium project (https://hervarium.cnag.eu).

## Overview

Although most endogenous retroviruses (ERVs) have undergone extensive sequence decay, some loci retain well-preserved retroviral protein domains or overlap substantially with annotated genes. Comparing these features between humans and mice may help clarify differences between their ERV repertoires and their relevance to disease research. Here, using protein-domain annotations from human and mouse ERV loci, we identified loci retaining at least 90% HMM coverage for each of five core retroviral domains (GAG, AP, RT, RNaseH and INT). The number of these complete insertions was compared between species, and the ERV families that maintain complete insertions were determined. Lastly, the human and mouse annotated genes that had at least 80% of their gene bodies overlapped by ERVs were studied.

## Project structure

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

## Bibliography

## Authors
Sanu Maya Montalbán Ferrer<sup>1,5</sup>, Maitane Ostolaza Etxebeste<sup>1,5</sup>, Aurora Pujol<sup>2,3,4</sup>, Anna Esteve Codina<sup>5,6</sup> & Tomàs Montserrat Ayuso<sup>1,5,6</sup>

* <sup>1</sup> Universitat de Vic – Universitat Central de Catalunya (UVic-UCC), C. de la Laura, 13, 08500 Vic, Spain
* <sup>2</sup> Neurometabolic Diseases Laboratory, Bellvitge Biomedical Research Institute (IDIBELL), Barcelona, Spain
* <sup>3</sup> Centre for Biomedical Research on Rare Diseases (CIBERER), Instituto de Salud Carlos III, Madrid, Spain
* <sup>4</sup> Catalan Institution of Research and Advanced Studies (ICREA), Barcelona, Spain
* <sup>5</sup> Centre Nacional d'Anàlisi Genòmica (CNAG), 08028 Barcelona, Spain
* <sup>6</sup> Universitat de Barcelona (UB), Barcelona, Spain
