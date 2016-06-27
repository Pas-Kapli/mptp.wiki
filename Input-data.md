`--tree_file filename`

The input file for `mptp` is a **binary rooted phylogenetic tree** in **newick format**. 

The inference of a phylogenetic tree may be conducted with a Maximum Likelihood (e.g. [RAxML](https://github.com/stamatak/standard-RAxML), [PhyML](https://github.com/stephaneguindon/phyml)) or Bayesian Inference (e.g. [MrBayes](http://mrbayes.sourceforge.net/), [ExaBayes](https://github.com/aberer/exabayes)) approach. Maximum Likelihood phylogenetic trees are always binary phylogenetic trees that can be used immediately as input files in `mptp`. Bayesian Inference methods result in a collection of trees that are post-analysis summarized in a single consensus tree. To produce a binary tree in the latter case summarize the results under the option that forces all splits of the tree to be present (e.g in MrBayes use the Contype = "allcompat" and the MRE option in consensus options in ExaBayes).

If the input phylogenetic tree is not already rooted from the phylogenetic inference step root it in `mptp` by providing the `--outgroup` option (see corresponding wiki page) 

[example newick file](https://raw.githubusercontent.com/xflouris/assets/master/mptp/wiki/trees/RAxML_bestTree.Clubiona)

## Pre-processing
## Tree file and outgroup specification
### Unique haplotypes
### Tree inference
### Estimation of minimum branch length