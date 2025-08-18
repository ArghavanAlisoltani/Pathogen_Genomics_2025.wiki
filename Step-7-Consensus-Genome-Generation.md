Step 7: Consensus Genome Generation ✍️
Goal: Create a single FASTA sequence that represents the genome of the virus in your sample.

We use Samtools and BCFtools to apply the identified variants from the VCF file to the reference genome.

```

# Create a directory for the consensus sequence
mkdir -p 5_consensus

# Generate the consensus sequence
bcftools consensus -f reference.fasta 4_variants/variants.vcf > 5_consensus/consensus.fasta
This command takes the reference FASTA and replaces bases at variant sites with the information from your VCF file. Positions with low coverage will typically be represented by an 'N'.

```