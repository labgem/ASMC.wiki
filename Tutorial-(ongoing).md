# Requirement
[Installation](https://github.com/labgem/ASMC?tab=readme-ov-file#installation) and [Configuration](https://github.com/labgem/ASMC?tab=readme-ov-file#configuration) steps must be completed before this part.

# Preface
This tutorial describes how to run ASMC on a family of homologous proteins, named Amine Dehydrogenases (AmDHs), when the active site residues are known (cf. [ASMC with user-refined pocket](https://github.com/labgem/ASMC/wiki/Options-and-Usages#asmc-with-user-refined-pockets---recommended)).

A directory named `tutorial/` is available at ASMC/docs/ and contains the following input files:
- `ADH4.pdb` : PDB ID 6G1M, chain B. 
- `DH35.pdb` : PDB ID 6IAU, chain B.
- `DHP6.pdb` : PDB ID 6IAQ, chain A.
- `MATA.pdb` : PDB ID 7ZBO, chain A.
- `pocket.csv` : list of amino acid residues considered as part of the active site.
- `sequences.fasta` : a set of 954 protein sequences in FASTA format (950 AmDHs + 4 reference AmDHs).

The last file required is `reference_file` which must be written as follows, replacing `<path_to_ASMC>` with the path to where the ASMC repository was downloaded:
```
<path_to_ASMC>/ASMC/docs/tutorial/ADH4.pdb
<path_to_ASMC>/ASMC/docs/tutorial/DH35.pdb
<path_to_ASMC>/ASMC/docs/tutorial/DHP6.pdb
<path_to_ASMC>/ASMC/docs/tutorial/MATA.pdb
```

NB: if the active site is unknown, please consider this [section](https://github.com/labgem/ASMC/wiki/Options-and-Usages#asmc-default).

# Usage
Change the working directory for `<path_to_ASMC>/ASMC/docs/tutorial/` and run ASMC with `reference_file`, `pocket.csv` and `sequences.fasta` called with the `-r`, `-p` and `-s` options, respectively.
```
cd <path_to_ASMC>/ASMC/docs/tutorial/
python ASMC/run_asmc.py --log run_asmc.log --threads 6 -r reference_file -p pocket.csv -s sequences.fasta
```

The whole process can be verified by checking the file `run_asmc.log`.

Once completed, the following output file are available:
- `models.txt` : 
- `identity_targets_refs.tsv` : 
- `active_site_alignment.fasta` : 
- `groups_0.12_min_5.tsv` : 
- `GX.fasta` : 5 groups with X = [-1:3]
- `groups_logo.png` : 
- `models/` : 
- `pairwise/`: 
- `superposition/` : 

## Analyze ASMC outputs
Scripts were designed to further analyze ASMC clusters:
- [`stats.py`](https://github.com/labgem/ASMC/wiki/Useful-scripts#retrieve-unique-active-sites-and-obtain-some-statistics)
- [`zoom_active_site.py`](https://github.com/labgem/ASMC/wiki/Useful-scripts#visualisation-with-pymol)
- [`groups_tsv_to_csv.py`](https://github.com/labgem/ASMC/wiki/Useful-scripts#format-groups-output-to-csv)
- [`extract_aa.py`](https://github.com/labgem/ASMC/wiki/Useful-scripts#extract-amino-acid-at-a-queried-position)
