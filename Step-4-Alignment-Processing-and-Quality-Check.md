Step 4: Alignment Processing and Quality Check 📊
Goal: Convert the alignment file to a more manageable format (BAM), sort it, and check alignment statistics.

We use Samtools for all post-alignment processing.

```

# Step 4.1: Convert SAM to binary BAM format
samtools view -bS 3_alignment/sample.sam > 3_alignment/sample.bam

# Step 4.2: Sort the BAM file by genomic coordinates
samtools sort 3_alignment/sample.bam -o 3_alignment/sample.sorted.bam

# Step 4.3: Index the sorted BAM file for fast access
samtools index 3_alignment/sample.sorted.bam

# Step 4.4: Get alignment statistics
samtools flagstat 3_alignment/sample.sorted.bam > 3_alignment/alignment_stats.txt

```
The alignment_stats.txt file will show you key metrics like the total number of reads and the percentage that successfully mapped to the reference genome.