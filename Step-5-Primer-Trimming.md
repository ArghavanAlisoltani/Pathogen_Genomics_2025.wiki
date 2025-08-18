Step 5: Primer Trimming
Goal: For amplicon data, we must remove the primer sequences from the reads to avoid calling them as false variants.

We use iVar to trim primer sequences based on the locations defined in a BED file.

```
# Trim primers from the sorted BAM file
ivar trim -i 3_alignment/sample.sorted.bam -b your_primers.bed -p 3_alignment/sample.trimmed.bam
-b your_primers.bed: Provide the BED file corresponding to your amplicon primer panel.
```

This creates sample.trimmed.bam, which is ready for variant calling.