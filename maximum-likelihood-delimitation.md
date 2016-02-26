Given a rooted binary tree *T=(V,E)*, we want to partition its tips into disjoint sets (called species). Since we apply the Phylogenetic Species Concept, we require that each species is a monophyletic subtree. We denote the set of edges in the tree belonging to the subtree of species *i* by *E<sub>i</sub>*. For each species, we assume that the branch lengths within the species follow an exponential distribution. We fit the between species edges, denoted by *E<sub>s</sub>*, to an exponential process as well. In both PTP and mPTP, we then want to find a delimitation that maximizes the likelihood of the partition of branch lengths.

# Single-rate PTP
In the single-rate PTP model, all species share the same lambda. This means that every species evolved with the same rate.
More formally, we want to maximize the likelihood

![](https://raw.githubusercontent.com/xflouris/assets/master/mptp/images/likelihood/formula_PTP.png)

# Multi-rate PTP
In the mPTP model, each species has its own lambda. This means that each species evolved with a different rate. In this case, we want to maximize the likelihood

![](https://raw.githubusercontent.com/xflouris/assets/master/mptp/images/likelihood/formula_mPTP.png)

# Usage
You can specify which model you want to be optimized by specifying either `--single` for the PTP model or `--multi` for the mPTP model. By default, `--multi` will be used.