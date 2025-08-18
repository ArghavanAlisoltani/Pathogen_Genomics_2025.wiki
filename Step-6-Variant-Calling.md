Step 6: Variant Calling 🔍
Goal: Identify single nucleotide polymorphisms (SNPs) and insertions/deletions (indels) in our sample compared to the reference.

We use Samtools mpileup and BCFtools call to identify variants and create a Variant Call Format (VCF) file.

```

# Create a directory for variant calls
mkdir -p 4_variants

# Re-sort and index the primer-trimmed BAM
samtools sort 3_alignment/sample.trimmed.bam -o 4_variants/sample.final.bam
samtools index 4_variants/sample.final.bam

# Call variants
samtools mpileup -uf reference.fasta 4_variants/sample.final.bam | \
  bcftools call -mv -Ov -o 4_variants/variants.vcf
samtools mpileup: Compiles the base information from the aligned reads at each position.
```

bcftools call: Identifies the variants from the pileup data. The output is variants.vcf.