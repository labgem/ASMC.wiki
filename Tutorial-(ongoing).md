# Introduction
ASMC aims at highlighting the amino acid diversity that composes the active site of a given homologous protein family. To illustrate this, this tutorial presents the different steps to analyze the BKACE family, previously described by [Bastard et al.](http://www.nature.com/doifinder/10.1038/nchembio.1387), using the ASMC workflow.

# Selection of reference structure(s)
Given ASMC relies on homology modeling, it requires at least one reference protein structure as template. Nevertheless,  more relevant groups are obtained by increasing the number of reference protein structures. Reference structures should be carefully selected under the biological context (open/close state, monomer, ligands, enzymatic results...) and priority should be given to high-resolution holo structures, namely protein-ligand complexes, since active sites are often better characterized.

#
Homological modeling is the critical step, as the structural constraints imposed by the selected reference structures may generate irrelevant models that could ultimately be misclassified.