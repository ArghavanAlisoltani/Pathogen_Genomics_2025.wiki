Step 2: Read Trimming and Filtering ✂️
Goal: Remove low-quality bases and adapter sequences from the reads.

We use Trimmomatic to clean our reads, improving alignment accuracy.

```

# Create a directory for trimmed reads
mkdir -p 2_trimmed_reads
```
```
# Run trimmomatic on both forward and reverse reads
trimmomatic PE -phred33 \
  sample_R1.fastq.gz sample_R2.fastq.gz \
  2_trimmed_reads/trimmed_paired_R1.fastq.gz 2_trimmed_reads/trimmed_unpaired_R1.fastq.gz \
  2_trimmed_reads/trimmed_paired_R2.fastq.gz 2_trimmed_reads/trimmed_unpaired_R2.fastq.gz \
  ILLUMINACLIP:adapters.fa:2:30:10 \
  SLIDINGWINDOW:4:20 \
  MINLEN:36
```

PE: Specifies paired-end reads.

ILLUMINACLIP: Removes adapter sequences (provide your adapter FASTA file).

SLIDINGWINDOW:4:20: Trims when the average quality in a 4-base window drops below 20.

MINLEN:36: Discards reads shorter than 36 bases after trimming.