Welcome to the Pathogen_Genomics_2025 wiki!

This repository accompanies the Pathogen Genomics 2025 course. It serves as a
--
collaborative space for exploring pathogen genomes and practicing
bioinformatics techniques for sequence analysis and interpretation.

## Prerequisites

Before starting, you'll need several command-line tools. We highly recommend installing them in a dedicated Conda environment.

1. **Install Conda/Miniconda**: If you don't have it, follow the instructions at the Conda installation guide.
2. **Create Conda Environment**:

```bash
conda create -n sars-cov2-analysis -c bioconda -c conda-forge fastqc trimmomatic bwa samtools bcftools ivar nextclade
```
3. **Activate the Environment**:

```bash
conda activate sars-cov-2-analysis
```
4. **Download Reference Data**: You'll need the SARS-CoV-2 reference genome (Wuhan-Hu-1) and a BED file defining the primer locations for your amplicon scheme (e.g., ARTIC v3/v4).



# Pathogen Genomics Analysis Workflow

## Table of Contents
1. [Step 1: Raw Read Quality Control (QC)](Step-1-Raw-Read-Quality-Control-QC)
2. [Step 2: Read Trimming and Filtering](Step-2-Read-Trimming-and-Filtering)
3. [Step 3: Alignment to Reference Genome](Step-3-Alignment-to-Reference-Genome)
4. [Step 4: Alignment Processing and Quality Check](Step-4-Alignment-Processing-and-Quality-Check)
5. [Step 5: Primer Trimming](Step-5-Primer-Trimming)
6. [Step 6: Variant Calling](Step-6-Variant-Calling)
7. [Step 7: Consensus Genome Generation](Step-7-Consensus-Genome-Generation)
8. [Step 8: Clade and Lineage Assignment](Step-8-Clade-and-Lineage-Assignment)
