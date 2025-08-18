Step 8: Clade and Lineage Assignment 🌳
Goal: Assign the generated consensus genome to a known phylogenetic clade (e.g., 21L Omicron) and Pango lineage (e.g., BA.2).

We use Nextclade, a powerful tool for this purpose.

```
# Create a directory for the Nextclade output
mkdir -p 6_nextclade

# Run Nextclade on the consensus FASTA file
nextclade run \
  --input-fasta 5_consensus/consensus.fasta \
  --output-tsv 6_nextclade/nextclade_output.tsv \
  --output-tree 6_nextclade/nextclade.auspice.json
```

The primary output is nextclade_output.tsv, a tab-separated file containing the assigned clade, lineage, QC metrics, and a list of identified mutations.