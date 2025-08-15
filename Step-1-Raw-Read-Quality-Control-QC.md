Step 1: Raw Read Quality Control (QC) 🔬
Goal: Assess the quality of the raw sequencing reads to identify potential issues.

We use FastQC to generate a comprehensive quality report for our raw read files (sample_R1.fastq.gz and sample_R2.fastq.gz).

```
# Create a directory for the QC results
mkdir -p 1_quality_control
```

```
# Run FastQC on both forward and reverse reads
fastqc sample_R1.fastq.gz sample_R2.fastq.gz -o 1_quality_control/
```

What to check in the report:

Per base sequence quality: Ensure the quality scores (Phred scores) are high across the reads (ideally >30).

Adapter Content: Check for the presence of sequencing adapters that need to be removed.