# Get percentage identity between targets and reference(s)

When modelling is carried out by MODELLER (ASMC default), the percentage of identity between the target sequences and the reference structure(s) is calculated. This information is used to determine the reference(s) that will be used to model and align the target. Active sites are extracted on the basis of the alignment between the targets and their respective reference. 

To extract and cluster the active sites from a MSA with multiple reference sequences, it's necessary to first pass the file `identity_targets_refs.tsv` to `run_asmc.py`.

The script `ASMC/asmc/compute_perc_id.py` is used to create this file.

```
usage: compute_perc_id.py [-h] (-s  | -m ) (-r  | -R )

options:
  -h, --help       show this help message and exit
  -s , --seqs      multi fasta file
  -m , --models    file containing all PDB paths
  -r , --ref-str   file containing the reference structure paths
  -R , --ref-seq   file containing the reference sequences id
```
User must provide a set of homologous protein sequences and a [reference sequence file](https://github.com/labgem/ASMC/wiki/File-Format#reference-sequence-file) called by the `--ref-seq` option.

```
python ASMC/asmc/compute_perc_id.py -s sequences.fasta --ref-seq ref_seq.txt
```

It's also possible to use the script to choose a reference structure for a set of AlphaFold structures or other pre-build models.

command
```
python ASMC/asmc/compute_perc_id.py -r models.txt --ref-str ref_str.txt
``` 
output:
- identity_targets_refs.tsv

*ref_str.txt* should contain the path of one structure reference per line. See File Format for an example.

# Extract amino acid at a specific position

The script `ASMC/asmc/extract_aa.py` extracts the lines of groups_x_min_y.tsv that contain a specific amino acid or residue type at a specific position.

```
usage: extract_aa.py [-h] -f  -p  -a  [-g]

options:
  -h, --help        show this help message and exit
  -f , --file       tsv file from run_asmc.py
  -p , --position   position where to find the specified amino acid type, e.g: 5
  -a , --aa-type    amino acid type to search, must be either 1-letter amino acid, 'aromatic', 'acidic', 'basic', 'polar' or 'hydrophobic'
  -g , --group      group id, if not used, search in all groups
```

command
```
python ASMC/asmc/extract_aa.py -f groups_x_min_y.tsv -p 5 -a Y
```

Outputs are displayed in the stdout.

Note: the position numbering corresponds to the position in the active sites sequences in the groups_x_min_y.tsv, e.g, in the sequence NSCGYLRH, the 5th position is the Y. 

# Compare active sites from different methods

The script `ASMC/asmc/compare_active_site.py` returns the comparison of active sites present in groups_x_min_y.tsv.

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

# Retrieve unique active sites and obtain some statistics

The script `ASMC/asmc/stats.py` returns the unique active sites per group and some statistics.

command
```
python ASMC/asmc/stats.py groups_x_min_y.tsv
```
outputs:
- unique_sequences.tsv
- groups_stats.tsv

# Visualisation with Pymol

The script `ASMC/asmc/zoom_active_site.py` should be used in the Pymol console. It runs some Pymol commands to show the superposed active site residues. To visualise the active sites:

- Open Pymol and set a directory containing **all the ASMC outputs** as working directory
- Use the command `run <path>/ASMC/asmc/zoom_active_site/py` to load the functions
- Use the command `target ID`, where ID is the ID of a built model, to load the target model and his reference structure
- Use the `active_site pocket.csv` to zoom on the two active sites

The last command displays the list of corresponding positions in the Pymol console, e.g:
```
Ref - Target
189 SER - 94 VAL
190 THR - 95 SER
191 GLY - 96 SER
192 ILE - 97 ILE
193 CYS - 98 CYS
197 SER - 102 ALA
200 LEU - Gap
202 PHE - 103 ALA
235 THR - 131 ASP
268 PRO - 163 PRO
271 GLN - 166 GLN
272 TYR - 167 TYR
275 TYR - Gap
278 GLU - 170 SER
```

# Format groups output to CSV

The script `ASMC/asmc/groups_tsv_to_csv` transforms a groups_x_min_y.tsv to a csv file. In the new file, each position in the sequence is in its own column.

```
usage: groups_tsv_to_csv.py [-h] -f  [-n]

options:
  -h, --help    show this help message and exit
  -f , --file   Group tsv file returned by run_asmc.py
  -n , --name   output name without extension
```
command:
```
python /home/tbailly/aladin/ASMC/asmc/groups_tsv_to_csv.py -f groups_x_min_y.tsv 
```
output:
- groups_x_min_y.csv (default name)