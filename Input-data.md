# Input tree 

`--tree_file tree_filename`

The input file for `mptp` is a **binary rooted phylogenetic tree** in **newick format**. 

The inference of a phylogenetic tree may be conducted with a Maximum Likelihood (e.g. [RAxML](https://github.com/stamatak/standard-RAxML), [PhyML](https://github.com/stephaneguindon/phyml)) or Bayesian Inference (e.g. [MrBayes](http://mrbayes.sourceforge.net/), [ExaBayes](https://github.com/aberer/exabayes)) approach. Maximum Likelihood phylogenetic trees are always binary phylogenetic trees that can be used immediately as input files in `mptp`. Bayesian Inference methods result in a collection of trees that are post-analysis summarized in a single consensus tree. To produce a binary tree in the latter case summarize the results under the option that forces all splits of the tree to be present (e.g in MrBayes use the Contype = "allcompat" and the MRE option in consensus options in ExaBayes).

If the input phylogenetic tree is not already rooted from the phylogenetic inference step root it in `mptp` by providing the `--outgroup` option (see corresponding wiki page) 

[example newick file](https://raw.githubusercontent.com/xflouris/assets/master/mptp/wiki/trees/RAxML_bestTree.Clubiona)

# Estimation of minimum branch length

`--minbr_auto` and `--minbr`

During phylogenetic inference, the topology of the tree is forced to remain binary at all steps of the optimization in most common implementations. Therefore, very short non-zero branch lengths are enforced among identical sequences, to retain the binary shape of the tree. These branch lengths are significantly smaller than the remaining ones, and thus, it is probable that the method falsely classifies these two groups of branch lengths into speciation and coalescent processes, respectively. To avoid this type of error, prior to the delimitation inference you can automatically detect the correct minimum branch length threshold with the `--minbr_auto` option. For this step of the analysis, both, the phylogenetic tree, and the alignment are required. Subtrees exclusively comprising branch lengths smaller or equal to this threshold are subsequently ignored in the delimitation step.

The command line for detecting the minimum branch length threshold, would be:

`mptp --tree_file tree_filename  --minbr_auto fasta_filename --output_file output_filename `

The minimum branch length threshold will be printed in the screen and it will also be stored in the output file. Subsequently you can specify this value for the delimitation step with the `--minbr switch`. For example:

`mptp --tree_file RAxML_bestTree.Clubiona --output_file Clubiona_delimitation --ml --multi --minbr 0.0009330519`



 
