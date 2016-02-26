Given a rooted binary tree *T=(V,E)*, we want to partition its tips into disjoint sets (called species). Since we apply the Phylogenetic Species Concept, we require that each species is a monophyletic subtree. We denote the set of edges in the tree belonging to the subtree of species *i* by *E<sub>i</sub>*. For each species, we assume that the branch lengths within the species follow an exponential distribution. We fit the between species edges, denoted by *E<sub>s</sub>*, to an exponential process as well. In both PTP and mPTP, we then want to find a delimitation that maximizes the likelihood of the partition of branch lengths.

## Single-rate Poisson tree process
In the single-rate PTP model, all species share the same lambda. This means that every species evolved with the same rate.
More formally, we want to maximize the likelihood

![](https://raw.githubusercontent.com/xflouris/assets/master/mptp/images/likelihood/formula_PTP.png)

### Likelihood-Ratio-Test
In single-rate PTP, we compare the maximum likelihood delimitation obtaining by our heuristic to the null model. The null model is a delimitation that groups all tips of the tree into one single species. We perform a p-value test in order to decide whether to keep the null model or reject the null model and use the maximum likelihood delimitation instead.

## Multi-rate Poisson tree process
In the mPTP model, each species has its own lambda. This means that each species evolved with a different rate. In this case, we want to maximize the likelihood

![](https://raw.githubusercontent.com/xflouris/assets/master/mptp/images/likelihood/formula_mPTP.png)

### Multi-Model Comparison
Since multi-rate mPTP compares models with a different number of parameters (as there is a separate lambda for each species), we cannot use the p-value test in mPTP. Instead, we use the Akaike Information Criterion to decide which number of species fits best to the given data (the tree). This approach avoids oversplitting the taxa into too many species.

## Which Model should I use?
The PTP model assumes that all species share the same rate of evolution. The mPTP (multiple Poisson-tree-processes) model is an improvement of the PTP model that assigns each species its own rate of coalescence. Empirically, we suggest you to use the newer mPTP method as it solves the problem of oversplitting into too many species (a problem that frequently occurs when using PTP) by applying multimodel comparison using the Akaike Information Criterion.


However, there is one thing that you should not forget: Both the PTP and the mPTP model are very simple. Thus, please do not use these tools as the only way to delimit species. Both methods were developed to estimate biodiversity in different samples, i.e. for comparing the number of species between different datasets. If the split between different species happened very recently, there was no time for them to separate into different monophyletic clades yet.

## Usage
You can specify which model you want to be optimized by specifying either `--single` for the PTP model or `--multi` for the mPTP model. By default, `--multi` will be used. If you want to use the single-rate PTP model, you can specify the p-value that will be used by the `--pvalue` command line option.