# Introduction
ASMC is a precision tool for deciphering the amino acid diversity that composes the active site of a given homologous protein family. As example, this tutorial presents the different steps to analyze the AmDH family, using the ASMC workflow.

# Preface
## Selection of reference structure(s)
This step is critical since ASMC relies on the homology modeling step to obtain relevant 3D models, i.e. the structural constraints imposed by the selected reference structure(s) may generate irrelevant models that could ultimately be misclassified. The subsequent goal is to identify interesting 3D conformations of your queried protein within the Protein Data Bank (PDB). Reference structure(s) should be carefully chosen under the biological context (open/close state, monomer, ligands, enzymatic results...) and **priority should be given to high-resolution holo structures**, namely protein-ligand complexes, since active sites are often better characterized.  

Regarding the AmDH family, ASMC groups were found to be more relevant when increasing the number of reference protein structures: AmDH4, MsmeAmDH and CfusAmDH being representative of G1-G2, G3 and G4 groups, respectively.

## Active site pocket
ASMC analyses amino acid diversity of protein active sites either given by the user or directly predicted through the ASMC workflow. We advise users to **carefully define their queried active site by selecting its amino acid composition based on their own experience (enzymatic assays, mutation, docking...) or literature**.

Regarding the AmDH family, automated prediction of the active site was not satisfying, as the NAD(P)-binding domain is fused with the substrate-binding pocket and should not be part of the analysis. Consequently, the active site was defined manually with 21 residues belonging to the first sphere around the ligand and which proved to be important and/or crucial for the enzymatic reaction.  

# Main
## Run ASMC
Once the relevant reference structures have been selected, here are the steps to follow to run the ASMC workflow, depending on whether or not users know the active site to be studied.

### Unknown active site
It is possible to run ASMC in a blind way - the algorithm will then chose the best-ranked P2RANK pocket as the pocket reference to be used for both the structural alignment and clustering steps (cf. [ASMC default](https://github.com/labgem/ASMC/wiki/Options-and-Usages#asmc-default)).
```
python ASMC/run_asmc.py --log run_asmc.log --threads 6 -r reference_file -s sequences.fasta
```
However, we recommend users to carefully define their active site as follows:
1. predict binding pockets using P2RANK with the option `--end pocket` (cf. [Pocket Search](https://github.com/labgem/ASMC/wiki/Options-and-Usages#pocket-search)).
2. manually check all predicted pockets.
3. create a [`pocket.csv`](https://github.com/labgem/ASMC/wiki/File-Format#pocket-csv-file) file with a list of relevant amino acids.
4. run the ASMC workflow as presented in the **Known active site** section below.

### Known active site
Once the [`pocket.csv`](https://github.com/labgem/ASMC/wiki/File-Format#pocket-csv-file) file is available, run ASMC with the `-p` option (cf. [ASMC with user-refined pocket](https://github.com/labgem/ASMC/wiki/Options-and-Usages#asmc-with-user-refined-pockets---recommended)).
```
python ASMC/run_asmc.py --log run_asmc.log --threads 6 -r reference_file -p pocket.csv -s sequences.fasta
```

## Analyze ASMC outputs
Scripts were designed to further analyze ASMC clusters:
- [`stats.py`](https://github.com/labgem/ASMC/wiki/Useful-scripts#retrieve-unique-active-sites-and-obtain-some-statistics)
- [`zoom_active_site.py`](https://github.com/labgem/ASMC/wiki/Useful-scripts#visualisation-with-pymol)
- [`groups_tsv_to_csv.py`](https://github.com/labgem/ASMC/wiki/Useful-scripts#format-groups-output-to-csv)
- [`extract_aa.py`](https://github.com/labgem/ASMC/wiki/Useful-scripts#extract-amino-acid-at-a-queried-position)

## Compare ASMC methods
