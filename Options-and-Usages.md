# Command line options

`usage: run_asmc.py [-h] [-o] [-t] [-l] [--end {pocket,modeling,alignment,clustering,logo}] [-r] [-p] [--chain] (-s  | -m  | -M  | -a ) [--id] [-e] [--min-samples] [--test {0,1}] [-w] [--prefix] [--format]`

Help message:
```
options:
  -h, --help            show this help message and exit
  -o , --outdir         output directory [default: ./]
  -t , --threads        number of cpu threads [default: 6]
  -l , --log            log file path, if it's not provided the logs are display in the stdout
  --end {pocket,modeling,alignment,clustering,logo}
                        indicates at which step to stop [default: logo]

Reference Structures options:
  -r , --ref            file containing paths to all references
  -p , --pocket         file indicating for each reference, the chain and the active site positions. If no file is provided, P2RANK is run to detect pockets
  --chain               specifies chains for pocket search, separated by ',' only used if --pocket isn't provided [default: all]

Targets options:
  If --seqs is given, homology modeling is performed. If --models is given, homology modeling is not performed and if --active-sites or --msa is given just the clustering is performed

  -s , --seqs           multi fasta file
  -m , --models         file containing paths to all models and for each model, his reference
  -M , --msa            file indicating active site positions for each reference, identity_targets_refs path and the path of a MSA
  -a , --active-sites   active sites alignment in fasta format, can be used to create subgroup
  --id                  percent identity cutoff between target and reference to build a model of the target, only used with -s, --seqs [default: 30.0]

Clustering options:
  -e , --eps            maximum distance between two samples for them to be considered neighbours [0,1] [default: auto]
  --min-samples         the number of samples in a neighbourhood for a point to be considered as a core point [default: auto]
  --test {0,1}          0: use the --eps value, 1: test different [default: 0]values
  -w , --weighted-pos   pocket position with more weight for clustering, positions are numbered from 1 to the total number of positions. To give several positions, separate them with commas, e.g: 1,6,12

Sequence logo options:
  --prefix              prefix for logo title before the cluster id [default: G]
  --format              file format for output logos, 'eps' or 'png' [default: 'png']
```

# Usages

The options to be used vary according to the data that the user can provide as input.

## Sequences - References structures

command:
```
python ASMC/run_asmc.py --threads 6 -r reference_file -s sequences.fasta
```
outputs:
- pocket.csv
- prank_outputs
- models/
- models.txt
- identity_targets_ref.tsv
- pairwise/
- superposition/
- active_site_alignment.fasta
- groups_x_min_y.tsv
- groups_logo.png
- fasta file for each group

## Sequences - References structures - Pockets

It is advisable to manually define the positions of interest, based on the literature or your own expertise.

command:
```
python ASMC/run_asmc.py --threads 6 -r reference_file -p pocket.csv -s sequences.fasta
```
outputs:
- models/
- models.txt
- identity_targets_ref.tsv
- pairwise/
- superposition/
- active_site_alignment.fasta
- groups_x_min_y.tsv
- groups_logo.png
- fasta file for each group

## Models - References structures - Pockets

If the models have already been built using MODELLER, AlphaFold or other method.

command:
```
python ASMC/run_asmc.py --threads 6 -r reference_file -p pocket.csv -m models.txt
```
outputs:
- pairwise/
- superposition/
- active_site_alignment.fasta
- groups_x_min_y.tsv
- groups_logo.png
- fasta file for each group

## Active sites alignment

This option allows you to re-cluster with different parameters or to create sub-groups of a previously obtained group.

command:
```
python ASMC/run_asmc.py --threads 6 -a active_sites_alignment.fasta
```
outputs:
- groups_x_min_y.tsv
- groups_logo.png
- fasta file for each group

To create sub-groups of a specific group, simply give the corresponding fasta file returned by a previous run, e.g for the G2 group:
```
python ASMC/run_asmc.py --threads 6 -a G2.fasta
```

## Multiple sequence alignment

ASMC doesn't run multiple sequence alignment. It's necessary to create your own multiple alignment in fasta format. Then, you should build a specific file to give at -M/--msa option. See File Format.

command:
```
python ASMC/run_asmc.py --threads 6 --msa msa.txt
```
outputs:
- active_sites_alignment.fasta
- groups_x_min_y.tsv
- groups_logo.png
- fasta file for each group