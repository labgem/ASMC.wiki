# Introduction
ASMC is a precision tool for deciphering the amino acid diversity that composes the active site of a given homologous protein family. Hence, this tutorial presents the different steps to analyze the AmDH family, using the ASMC workflow.

# Preface
## Selection of reference structure(s)
This step is critical since ASMC relies on the homology modeling step to obtain relevant 3D models, i.e. the structural constraints imposed by the selected reference structure(s) may generate irrelevant models that could ultimately be misclassified. The subsequent goal is to identify interesting 3D conformations of your queried protein within the Protein Data Bank (PDB). Reference structure(s) should be carefully chosen under the biological context (open/close state, monomer, ligands, enzymatic results...) and **priority should be given to high-resolution holo structures**, namely protein-ligand complexes, since active sites are often better characterized.  

Regarding the AmDH family, ASMC groups were found to be more relevant when increasing the number of reference protein structures: AmDH4, MsmeAmDH and CfusAmDH being representative of G1-G2, G3 and G4 groups, respectively.

## Active site pocket
ASMC analyses amino acid diversity of protein active sites either given by the user or directly predicted through the ASMC workflow. We advise users to **carefully define their queried active site by selecting its amino acid composition based on their own experience (enzymatic assays, mutation, docking...) or literature**.

Regarding the AmDH family, automated prediction of the active site was not satisfying, as the NAD(P)-binding domain is fused with the substrate-binding pocket and should not be part of the analysis. Consequently, the active site was defined manually with 21 residues belonging to the first sphere around the ligand and which proved to be important and/or crucial for the enzymatic reaction.  

