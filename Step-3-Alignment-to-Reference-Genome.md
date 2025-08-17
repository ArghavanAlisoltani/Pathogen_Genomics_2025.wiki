Step 3: Alignment to Reference Genome 🧬
Goal: Map the cleaned reads to the SARS-CoV-2 reference genome.

We use the BWA-MEM aligner. This process requires an indexed reference genome.

```

# Create a directory for alignment files
mkdir -p 3_alignment

# Step 3.1: Index the reference genome (only needs to be done once)
bwa index reference.fasta

# Step 3.2: Align the trimmed paired reads to the reference
bwa mem -t 4 reference.fasta \
  2_trimmed_reads/trimmed_paired_R1.fastq.gz \
  2_trimmed_reads/trimmed_paired_R2.fastq.gz > 3_alignment/sample.sam

```

This command produces a sample.sam file, which contains the detailed alignment information.

