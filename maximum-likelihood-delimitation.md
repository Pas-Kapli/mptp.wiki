#Overview of Command-line Parameters

Parameter                   | Explanation
--------------------------- | -----------------------------------------------------------------------------------
--ml                        | Maximum-likelihood heuristic.
--multi                     | Use one lambda per coalescent (this is default).
--single                    | Use one lambda for all coalescent.
--pvalue REAL               | Set p-value for LRT (default: 0.001)
--minbr REAL                | Set minimum branch length (default: 0.0001)

# Command line examples

The following command will execute a simple ML species delimitation inference, assuming a single coalescent rate averaged over all species.

```bash
$ mptp --tree_file tree_filename --output_file output_filename --ml --single --minbr 0.0009330519
```  
Similarly, the following command will execute a simple ML species delimitation inference, assuming a different coalescent rate for each delimited species.

```bash
$ mptp --tree_file tree_filename --output_file output_filename --mcmc 1000000 --multi --minbr 0.0009330519
```

