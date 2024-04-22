# Name convention

For structure file names, replace all characters such as `|`, `:` and `.` by `_`.

For sequence ID in fasta file, you could put any ID but, all `|`, `:` and `.` will be automatically replaced by `_`. However, for Uniprot headers like `sp|UniqueIdentifier|EntryName` or `tr|UniqueIdentifier|EntryName`, the `UniqueIdentifier` is extracted and used as sequence ID.

# Files

## Reference structure file

**Input of**:
- `ASMC/run_asmc.py` with the option `-r/--ref`
- `AMSC/asmc/compute_perc_id.py` with the option `-r/--ref-str`

Mandatory to runs ASMC based on structures.

This file contains one reference structure path per line, e.g:

```
/home/User/data/RefA.pdb
/home/User/data/RefZ.pdb
```

## Pocket csv file

**Input of**:
- `ASMC/run_asmc.py` with the option `-p/--pocket`

**Output of**:
- `ASMC/run_asmc.py` if the option `-p/--pocket` isn't provided

File used to indicates the active sites positions. The format is `ID,Chain,pos...`, e.g:

```
RefA,A,55,57,59,77,101,102,129,130,131,145,148
RefZ,A,89,91,93,118,142,143,170,171,172,197,198
```
if it's not provided, it's build by ASMC.

## Models file

**Input of**:
- `ASMC/run_asmc.py` with the option `-m/--models`
- `AMSC/asmc/compute_perc_id.py` with the option `-r/--ref-str`*

*_only the firts column is necessary._

**Output of**:
- `ASMC/run_asmc.py` if the option `-s/--seqs` is provided

File build by ASMC if the modelling steps is performed. Otherwise the file should be build by yourself and provided to `ASMC/run_asmc.py`, e.g:

```
/home/User/data/models/target_1.pdb /home/User/data/RefA.pdb
/home/User/data/models/target_2.pdb /home/User/data/RefZ.pdb
```

## Active sites alignment

**Input of**:
- `ASMC/run_asmc.py` with the option `-a/--active-sites`

**Output of**:
- `ASMC/run_asmc.py` if the option `-a/--active-sites` isn't provide
- `ASMC/run_asmc.py` also returns a fasta file for each group which can be used with the option `-a/--active-sites`

This is simply a fasta file containing all active site sequence that you want to clustered, e.g:
```
>A0A015SZL4
MGAPECWKFSRHHEYERD
>A0A015TUY7
MGAPECWKFSRHHEYERD
>A0A017H2J5
MGAPECWEKANLREYKGA
```

## Input for --msa options

**Input of**:
- `ASMC/run_asmc.py` with the option `-M/--msa`

The file should contains 2 information if only one reference is used:
- The active site positions in the reference sequence
- The path to the multiple sequence alignment

```
refA,55,57,59,77,101,102,129,130,131,145,148
/home/User/data/multiple_sequence_alignment.fasta
``` 

If they are multiple references, it's necessary to have the pocket positions of each references and to provided the path to a file like identity_targets_refs.tsv (see below)

```
refA,55,57,59,77,101,102,129,130,131,145,148
RefZ,A,89,91,93,118,142,143,170,171,172,197,198
/home/User/data/
/home/User/data/multiple_sequence_alignment.fasta
```

## Reference sequence file

**Input of**:
- `AMSC/asmc/compute_perc_id.py` with the option `-R/--ref-seq`

This file is an input of `ASMC/asmc/compute_perc_id.py` with the options `--ref-seq` and contains one reference ID per line, e.g:

```
RefA
RefZ
```

## groups_x_min_y.tsv

**Input of**:
- `AMSC/asmc/compare_active_site.py` with the option `-f1` and `-f2`
- `ASMC/asmc/groups_tsv_to_csv` with the option `-f/--file`

**Output of**:
- `ASMC/run_asmc.py`

The `x` correspond to the `-e/--eps` value of the `ASMC/run_asmc.py`. By default the value is `auto` so the value is automatically choose before the clustering based on the normalised distances distribution.

The `y` correspond to the `--min-samples` value. By default the value is `auto` so the value is `5` if the number of samples ≤ 1500 and 25 for more.

The format is `ID Active_site_sequence Group_id`, e.g:

```
ID1	ACQGINFIRVDYEIHIGMGGT	-1
ID2	SAEGINLMRNSFVQHVGHQGT	0
ID3	SAEGINFVRNSFVQHVGHQGT	0
ID4	SCEGVNFVRVDRLVHVGLIGT	1
ID5	SCEGVNFIRVDRLVHVGLIGT	1
```

Note: The group numbering start at `0` and `-1` is the ID for the outlier

## identity_targets_refs.tsv

**Input of**:
- `ASMC/run_asmc.py` as a path in a file to provided to the `-M/--msa`, see above

**Output**:
- `ASMC/run_asmc.py` if the `-s/--seqs` is provided (homology modelling performed by ASMC with MODELLER)
- `AMSC/asmc/compute_perc_id.py`

example for `AMSC/asmc/compute_perc_id.py`:

```
id1	refA	62.50
id2	refA	68.75
id3	refZ	68.75
id4	refZ	50.00
id5	refZ	62.50
```

Note: the identity_targets_refs.tsv returns by `ASMC/run_asmc.py` have 4th columns, the last columns contains the value of `--id` options