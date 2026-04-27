# Final Project Overview
**Author:** Leo Camino
**Course:** BIO724D_Spring2026

## Background



Structural coloration is a striking and biologically important trait in butterflies, arising from highly ordered nanoscale architectures within wing scales that selectively reflect specific wavelengths of light. Unlike pigment‑based coloration, structural colors are produced through precise cellular organization and optical interference, making them especially informative for studying how complex developmental processes are genetically encoded. In many butterflies, these traits play key roles in predator deterrence, mate recognition, and sexual signaling, yet their genetic basis remains incompletely understood.

<img width="1000" height="650" alt="image" src="https://github.com/user-attachments/assets/a408a471-0cfb-48f2-8a07-3830d5abfe37" />

The Neotropical butterfly genus Parides provides a powerful system for studying the evolution and development of structural coloration. Species within this genus exhibit pronounced sexual dimorphism, with males expressing elaborate structural colors that are absent or reduced in females. Importantly, different Parides clades show distinct nanostructural architectures that nevertheless converge on similar mimetic wing patterns, suggesting that similar ecological pressures have been met through diverse developmental solutions. Understanding how these complex nanostructures are produced during wing development requires identifying the genes and regulatory pathways that are differentially expressed across developmental stages and between sexes.

Transcriptomic approaches offer a direct means to link gene expression dynamics with the formation of structurally colored scales. By sampling wing tissue at multiple developmental timepoints and comparing males and females, RNA‑seq can reveal candidate genes and pathways underlying the emergence of structural coloration. However, applying RNA‑seq in Parides introduces several non‑trivial computational challenges that must be addressed before biologically meaningful inference is possible.

## Computational and Data‑Analytical Challenges

This project is focused on designing a robust and reproducible RNA‑seq analysis workflow for a non‑model organism under a multi‑factor experimental design.

First, the RNA‑seq libraries were prepared from total RNA rather than poly‑A‑selected RNA. As a result, I expect that a substantial fraction of reads originates from ribosomal RNA. If unaddressed, rRNA contamination inflates library sizes, reduces effective sequencing depth for protein‑coding genes, and complicates normalization and interpretation. Because samples are costly and biologically unique, discarding entire libraries is not a viable solution. This requires an in silico strategy for identifying and removing rRNA‑derived reads while preserving informative data.

Second, genomic resources for Parides are still under development. The available reference genome is draft quality and relies on computational gene predictions rather than a fully curated annotation. This complicates standard RNA‑seq workflows that assume well‑annotated transcriptomes and requires careful integration of multiple annotation sources.

Third, the biological questions motivating this work require explicit modeling of sex, developmental timepoint, and their interaction. This multi‑factor design increases sensitivity to metadata errors, batch effects, and technical artifacts, making quality control and validation steps central to the workflow.

Finally, the computational demands of splice‑aware alignment, genome indexing, and batch processing across many samples require the use of high‑performance computing resources. Workflow organization and reproducibility are therefore essential considerations.

## Aims

The overarching goal of this project is to design a reproducible RNA‑seq workflow capable of identifying gene expression patterns associated with structural coloration development in Parides butterflies.
Specifically, I aim to:

1. Implement a quality control and alignment pipeline suitable for total RNA‑seq data generated from a non‑model organism.
1. Identify ribosomal RNA loci in the Parides genome and remove rRNA‑derived reads in silico to recover informative mRNA signal.
1. Quantify gene expression across developmental timepoints and sexes and perform differential expression analyses addressing sex effects, developmental effects, and sex‑specific developmental trajectories.




