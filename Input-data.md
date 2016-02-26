`--tree_file filename`

The input file for `mptp` is a **binary rooted phylogenetic tree** in **newick format**. 

The inference of such a phylogenetic tree may be conducted with any Maximum Likelihood (e.g. [RAxML](https://github.com/stamatak/standard-RAxML), [PhyML](https://github.com/stephaneguindon/phyml)) or Bayesian Inference (e.g. [MrBayes](http://mrbayes.sourceforge.net/), [ExaBayes](https://github.com/aberer/exabayes)) phylogenetic methods. Maximum Likelihood phylogenetic trees are always single binary phylogenetic trees that can be used immediately as input files in `mptp`. Bayesian Inference methods result in a collection of trees that are post-analysis summarized in a single tree. To produce a binary tree in the latter case summarize the results under the option that forces all splits of the tree to be present (e.g "allcompat" in MrBayes, XXX in ExaBayes).

If the input phylogenetic tree is not already rooted from the phylogenetic inference step root it in `mptp` by providing the `--outgroup` option (see corresponding wiki page) 

example file

## Pre-processing
## Tree file and outgroup specification
### Unique haplotypes
### Tree inference
### Estimation of minimum branch length