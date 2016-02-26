Below is a complete list of all command-line options of `mptp`, grouped by category.

## General options
   Option           | Description
--------------------|----------------
`--help`            | Displays help information.
`--version`         | Displays version information.
`--quiet`           | Only output warnings and fatal errors to standard error output. Standard output is kept clean, and output is written only to files.
`--precision INT`   | Indicates the precision (number of digits) of the floating point number's decimal part in the output (default: 7)

## Input and output options

   Option                | Description
-------------------------|----------------
`--tree_file FILENAME`   | Tree file in newick format to load.
`--output_file FILENAME` | Pattern to be used for forming output files. See [Output files](https://github.com/Pas-Kapli/mptp/wiki/output-files) for a description of the generated output files.

## Maximum-likelihood delimitation

     Option           | Description
----------------------|----------------
`--ml --multi INT`    | Maximum-likelihood PTP delimitation with multiple with-in species distributions. The required parameter indices the number of MCMC steps.
`--ml --single INT`   | Maximum-likelihood PTP delimitation with a single with-in species distribution. The required parameter indices the number of MCMC steps.
`--pvalue REAL        | Set p-value for the Likelihood Ratio Test (LRT). (default: 0.001)

## Species delimitation with support values

     Option              | Description
-------------------------|----------------
`--mcmc --multi INT`     | Bayesian PTP delimitation with multiple with-in species distributions. The required parameter indices the number of MCMC steps.
`--mcmc --single INT`    | Bayesian PTP delimitation with a single with-in species distribution. The required parameter indices the number of MCMC steps.
`--mcmc_log INT`         | Log every `INT` sample of the run.
`--mcmc_burnin INT`      | Amount of Burn-in. Discard samples 1 to `INT`-1. Not specifying `--bayes_burnin` or setting it to 1 has the same effect (no samples are discarded).
`--mcmc_sample INT`      | Sample only every `INT` MCMC step.
`--mcmc_chains INT`      | Run multiple Bayesian chains.
`--seed INT`             | Seed for the pseudo-random number generator. When used  with `--bayes_chains X`, then the seed is used to generate `X` seeds, one for each chain. The output files of each chain contain the corresponding seed in the file-names.
`--mcmc_credible REAL`   | Credible interval.
`--mcmc_startnull`       | Start each chain with the null model delimitation.
`--mcmc_startml`         | Start each chain with the delimitation from the Maximum-Likelihood heuristic.
`--mcmc_startrandom`     | Start each chain with a random delimitation.

## Tree options

      Option           | Description
-----------------------|----------------
`--minbr REAL`         | Set minimum-branch length. All branch lengths smaller or equal to the specified, are ignored from the model. See the [Branch lengths](https://github.com/Pas-Kapli/mptp/wiki/branch-lengths) section for more information.
`--minbr_auto FILENAME`| Auto-detect and print the minimum branch length given the alignment file (currently FASTA). See [Detecting the minimum branch length](https://github.com/Pas-Kapli/mptp/wiki/detecting-the-minimum-branch-length)
`--outgroup TAXA`      | Specify a comma-separated list of taxon names that form the outgroup. In case of rooted trees, an outgroup is the [most recent common ancestor](https://en.wikipedia.org/wiki/Most_recent_common_ancestor) of the specified `TAXA` and is only relevant when specified together with a the `--outgroup_crop` option. In case of unrooted trees, the list `TAXA` must form all taxa from a complete subtree, and it is used to root the tree. See [Outgroups, cropping, rooting](https://github.com/Pas-Kapli/mptp/wiki/outgroups-cropping-rooting) for more information.
`--outgroup_crop`      | Crops the outgroup specified by `--outgroup`.

## Visualization options
      Option                | Description
----------------------------|----------------
`--svg_width INT`           |
`--svg_fontsize INT`        |
`--svg_tipspacing INT`      |
`--svg_legend_ratio <0..1>` |
`--svg_nolegend`            |
`--svg_marginleft INT`      |
`--svg_marginright INT`     |
`--svg_margintop INT`       |
`--svg_marginbottom INT`    |
`--svg_inner_radius INT`    |