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

command:
```
python ASMC/asmc/compute_perc_id.py -s sequences.fasta --ref-seq ref_seq.txt
```
output:
- identity_targets_refs.tsv

*ref_seq.txt* should contain one reference id per line. See File Format for an example.

It's also possible to use the script to choose a reference structure for a set of alphafold structures or others pre build models.

command
```
python ASMC/asmc/compute_perc_id.py -r models.txt --ref-str ref_str.txt
``` 
output:
- identity_targets_refs.tsv

*ref_str.txt* should contain the path of one structure reference per line. See File Format for an example.

# Extract amino acid at a specific position

The script `ASMC/asmc/extract_aa.py` allows to extract the lines of groups_x_min_y.tsv that contains a specific amino acid or a specific type at a specific positions.

```
usage: extract_aa.py [-h] -f  -p  -a  [-g]

options:
  -h, --help        show this help message and exit
  -f , --file       tsv file from run_asmc.py
  -p , --position   position where to find the specified amino acid type, e.g: 5
  -a , --aa-type    amino acid type to search, must be either 1-letter amino acid, 'aromatic', 'acidic', 'basic', 'polar' or 'hydrophobic
  -g , --group      group id, if not used search in all groups
```

command
```
python ASMC/asmc/extract_aa.py -f groups_x_min_y.tsv -p 5 -a Y
```

The outputs it's show in the stdout.

Note: the positions number correspond to the positions in the active sites sequences in the groups_x_min_y.tsv, so in the sequence NSCGYLRH, the 5th positions is the Y. 

# Compare active sites from different methods

To compare active sites obtained by different methods such alignment of models obtained by modeller, alignment of models obtained by alphafold or multiple sequences alignment. The script `ASMC/asmc/compare_active_site.py` returned the comparison of active sites present in groups_x_min_y.tsv.

```
usage: compare_active_site.py [-h] -f1  -f2  -id

options:
  -h, --help  show this help message and exit
  -f1         Group file 1
  -f2         Group file 2
  -id         identity_targets_refs.tsv
```

command
```
python ASMC/asmc/compare_active_site.py -f1 groups_x_min_y.tsv -f2 groups_a_min_b.tsv -id identity_targets_refs.tsv
```
output:
- active_site_checking.tsv

# Retrieves unique active sites and obtains some statistics

The script `ASMC/asmc/stats.py` returned the unique active sites per group and some statistics.

command
```
python ASMC/asmc/stats.py groups_x_min_y.tsv
```
outputs:
- unique_sequences.tsv
- groups_stats.tsv

# Visualisation with Pymol

# Adapt groups output to excel