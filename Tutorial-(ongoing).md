# Introduction
ASMC is a precision tool for deciphering the amino acid diversity that composes the active site of a given homologous protein family. Hence, this tutorial presents the different steps to analyze the AmDH family, using the ASMC workflow.

# Preface
## Selection of reference structure(s)
This step is critical since ASMC relies on the homology modeling step to obtain relevant 3D models, i.e. the structural constraints imposed by the selected reference structure(s) may generate irrelevant models that could ultimately be misclassified. The subsequent goal is to identify interesting 3D conformations of your queried protein within the Protein Data Bank (PDB). Reference structure(s) should be carefully chosen under the biological context (open/close state, monomer, ligands, enzymatic results...) and **priority should be given to high-resolution holo structures**, namely protein-ligand complexes, since active sites are often better characterized.  

Regarding the AmDH family, ASMC groups were found to be more relevant when increasing the number of reference protein structures: AmDH4, MsmeAmDH and CfusAmDH being representative of G1-G2, G3 and G4 groups, respectively.

## Active site pocket


