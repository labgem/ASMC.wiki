# Get percentage identity between targets and references

When modelling is carried out by the modeller, the percentage of identity between the target sequences and the reference structures is calculated. This information is used to determine the references that will be used to model and align the target. Active sites are extracted on the basis of the alignment between the targets and their reference. 

To extract and cluster the active sites from a MSA with multiple reference sequences, it's necessary to pass a specific file to `run_asmc.py`. 

The script `ASMC/asmc/compute_perc_id.py` is used to create this file.

```
usage: compute_perc_id.py [-h] (-s  | -m ) (-r  | -R )

options:
  -h, --help       show this help message and exit
  -s , --seqs      multi fasta file
  -m , --models    file containing all PDB paths
  -r , --ref-str   file contaning the reference structure paths
  -R , --ref-seq   file containing the reference sequences id
```

# Extract amino acid at a specific position

# Compare active site from different methods

# Retrieves unique active sites and obtains some statistics

# Visualisation with Pymol

# Adapt groups output to excel