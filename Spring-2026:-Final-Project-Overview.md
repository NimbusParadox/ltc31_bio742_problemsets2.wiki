# Final Project Overview
**Author:** Leo Camino

**Course:** BIO724D_Spring2026

## Background information


Structural coloration is a striking and biologically important trait in butterflies, arising from highly ordered nanoscale architectures within wing scales that selectively reflect specific wavelengths of light. Unlike pigment‑based coloration, structural colors are produced through precise cellular organization and optical interference, making them especially informative for studying how complex developmental processes are genetically encoded. In many butterflies, these traits play key roles in predator deterrence, mate recognition, and sexual signaling, yet their genetic basis remains incompletely understood.

<img width="1000" height="650" alt="image" src="https://github.com/user-attachments/assets/a408a471-0cfb-48f2-8a07-3830d5abfe37" />

The Neotropical butterfly genus Parides provides a powerful system for studying the evolution and development of structural coloration. Species within this genus exhibit pronounced sexual dimorphism, with males expressing elaborate structural colors that are absent or reduced in females. Importantly, different Parides clades show distinct nanostructural architectures that nevertheless converge on similar mimetic wing patterns, suggesting that similar ecological pressures have been met through diverse developmental solutions. Understanding how these complex nanostructures are produced during wing development requires identifying the genes and regulatory pathways that are differentially expressed across developmental stages and between sexes. 

Transcriptomic approaches offer a direct means to link gene expression dynamics with the formation of structurally colored scales. By sampling wing tissue at multiple developmental timepoints and comparing males and females, RNA‑seq can reveal candidate genes and pathways underlying the emergence of structural coloration. However, applying RNA‑seq in Parides introduces several non‑trivial computational challenges that must be addressed before biologically meaningful inference is possible.

## Computational and Data‑Analytical Challenges

This project is focused on designing a robust and reproducible RNA‑seq analysis workflow for a non‑model organism under a multi‑factor experimental design.

First, the RNA‑seq libraries were prepared from total RNA rather than poly‑A‑selected RNA. As a result, I expect that a substantial fraction of reads originates from ribosomal RNA. If unaddressed, rRNA contamination inflates library sizes, reduces effective sequencing depth for protein‑coding genes, and complicates normalization and interpretation. Because samples are costly and biologically unique, discarding entire libraries is not a viable solution. This requires an in silico strategy for identifying and removing rRNA‑derived reads while preserving informative data. Because the primary biological goal of this project is to compare gene expression across sexes, developmental timepoints, and their interaction, retaining large and variable fractions of rRNA reads would directly obscure biologically meaningful differences in mRNA expression.

Second, genomic resources for Parides are still under development. The available reference genome is draft quality and relies on computational gene predictions rather than a fully curated annotation. This complicates standard RNA‑seq workflows that assume well‑annotated transcriptomes and requires careful integration of multiple annotation sources.

Third, the biological questions motivating this work require explicit modeling of sex, developmental timepoint, and their interaction. This multi‑factor design increases sensitivity to metadata errors, batch effects, and technical artifacts, making quality control and validation steps central to the workflow.

Finally, the computational demands of splice‑aware alignment, genome indexing, and batch processing across many samples require the use of high‑performance computing resources. Workflow organization and reproducibility are therefore essential considerations.

## Aims

The overarching goal of this project is to design a reproducible RNA‑seq workflow capable of identifying gene expression patterns associated with structural coloration development in Parides butterflies.
Specifically, I aim to:

1. Implement a quality control and alignment pipeline suitable for total RNA‑seq data generated from a non‑model organism.
1. Identify ribosomal RNA loci in the Parides genome and remove rRNA‑derived reads in silico to recover informative mRNA signal.
1. Quantify gene expression across developmental timepoints and sexes and perform differential expression analyses addressing sex effects, developmental effects, and sex‑specific developmental trajectories.


## Data Sets

### Data formats

RNA‑seq libraries will be sequenced using Illumina paired‑end short‑read technology. The raw data consist of paired‑end RNA‑seq reads stored in compressed FASTQ format. Intermediate data products include trimmed FASTQ files, coordinate‑sorted BAM files, and genome annotation files in GFF and GTF formats. Final outputs consist of gene‑level count matrices suitable for downstream statistical analysis. **These data is being sequenced and annotated currently at Duke facilities).**

### Metadata

Sample metadata include biological sex, developmental timepoint, tissue type, and replicate identifiers. Correct alignment between metadata and count matrices is essential for multi‑factor differential expression modeling, particularly for interaction terms.

## Software

All software described above will be executed using batch job submission on the Duke Computing Cluster (DCC). Analyses will be run under the SLURM workload manager, with jobs launched from the command line using Bash scripts. This approach will allow scalable processing of large RNA‑seq datasets, support multi‑threaded execution where appropriate, and ensure consistent resource allocation across samples.

For software that depends on Python or has complex dependencies, isolated Conda environments will be used to manage installations and versions. Conda environments will be created and activated within SLURM job scripts so that analyses can be reproduced across computing sessions and cluster nodes. This strategy will prevent conflicts between system‑level software and user‑level packages and will facilitate long‑term maintenance of the workflow.

All batch scripts will explicitly specify required resources such as memory, CPU cores, and runtime limits. This will ensure compatibility with the DCC scheduling system and will promote reproducible and efficient execution of the workflow.

### fastp
Read trimming and quality control for short‑read sequencing data.
fastp is used to remove adapters, trim low‑quality bases, and filter short reads prior to alignment.

### STAR
Splice‑aware RNA‑seq aligner optimized for large eukaryotic genomes.
STAR is used for genome indexing and alignment of cleaned reads to the Parides reference genome.


### Barrnap
HMM‑based rRNA gene predictor for eukaryotic genomes.
Barrnap is used to identify nuclear and mitochondrial rRNA loci directly in the genome assembly.

### AGAT
Genome annotation toolkit.
AGAT tools are used to merge rRNA annotations with existing structural gene annotations.

### bedtools and samtools
Tools for genomic interval manipulation and BAM file processing.
These tools are used to remove reads overlapping rRNA loci and to index filtered BAM files.

### featureCounts
Gene‑level read quantification tool.
featureCounts is used to generate gene expression count tables from rRNA‑filtered BAM files.

### DESeq2
Differential expression analysis using negative binomial models.
DESeq2 is used to model gene expression differences associated with sex, developmental timepoint, and their interaction.


## Computing Needs

All analyses are performed on a high‑performance computing cluster. Genome indexing and splice‑aware alignment require substantial memory and cannot be performed reliably on a personal laptop. Intermediate BAM files also require significant disk space. Multi‑threading is used to reduce runtime for alignment and quantification steps.

## Workflow Organization & Reproducibility

The workflow is implemented using modular batch scripts corresponding to each analysis step. A standardized directory structure separates raw data, intermediate files, and final results. Software environments are managed using Conda and Mamba to ensure reproducibility.

Scripts, metadata templates, and example outputs will be version‑controlled and shared with the lab. Upon publication, the workflow will be made publicly available. Finally, a Quarto document will be open for reproducibility.


## Branch Points

* Determining whether rRNA contamination is severe enough to justify in silico filtering
* Evaluating whether samples cluster by biological variables rather than technical artifacts in PCA analyses
* Deciding whether interaction models are sufficiently supported to warrant downstream functional analyses

## Visualizations
Planned visualizations include the following examples (all generated on R):

* PCA plots for quality control and sample clustering
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/534e944d-c3af-4230-81a9-2522cc4eb2d4" />

* Heatmaps of differentially expressed and highly variable genes
<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/8fe4ce21-fa3b-4bf2-86b6-01cfb2145ee8" />

* Volcano plots summarizing effect sizes and adjusted p‑values
<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/3ad99956-4417-4018-b321-2da7ec76de9c" />


## Statistical and computational analysis

Interpreting the results of this workflow will require careful evaluation of both data quality and model assumptions. Several gut checks will be used to determine whether results are biologically meaningful or driven by technical artifacts.
At the data level, principal component analysis will serve as an initial quality control step. Meaningful results are expected to show clustering by biological variables such as developmental timepoint and sex, rather than by sequencing depth or batch‑like effects. Samples that cluster primarily by library size or show extreme separation from all others will be examined for technical issues, including residual ribosomal RNA contamination or metadata mismatches.

At the modeling level, differential expression analyses will be conducted using DESeq2, which assumes a negative binomial distribution of counts. Results will be considered credible when genes with high statistical significance also show effect sizes consistent with known biological processes, such as developmental regulation or sex‑biased expression in wing tissue. Conversely, large numbers of statistically significant genes with very small effect sizes or patterns inconsistent across timepoints will be treated with caution.

Interaction models will be interpreted conservatively. Significant Sex by Timepoint terms will be examined to ensure that they reflect coherent developmental trajectories rather than noise driven by low counts or outlier samples. Normalization diagnostics and dispersion estimates will be used to assess whether model assumptions are reasonably met.

## Final Considerations

This project represents an ongoing effort to design a computational framework for understanding the genetic basis of structural color formation in butterfly wings. By integrating transcriptomic data across developmental timepoints and sexes in a non‑model organism, this workflow will provide a foundation for identifying genes and pathways involved in the formation of complex wing scale nanostructures.

Structural coloration has long been recognized as biologically important, yet for several decades most molecular studies of butterfly wing patterning have focused primarily on pigment‑based coloration. While pigment pathways are essential for butterfly survival and reproduction, they do not fully explain the diversity of structural colors observed across taxa. This project will help shift attention toward the genetic mechanisms underlying nanostructural development, an area that remains comparatively underexplored.

The analytical challenges associated with this work are substantial, including incomplete genomic resources, ribosomal RNA contamination, and the need for multi‑factor statistical modeling. However, with careful data processing, quality control, and model design, this workflow will be capable of producing biologically meaningful results. In particular, it is expected to yield candidate genes that may play essential roles in the development of wing scale nanostructures.

Although this project is not intended to deliver definitive functional validation, it will establish a reproducible and extensible framework for future analyses. The insights gained from this workflow will directly inform follow‑up experiments and comparative studies, contributing to a deeper understanding of how complex structural traits arise and evolve in butterfly wings.

