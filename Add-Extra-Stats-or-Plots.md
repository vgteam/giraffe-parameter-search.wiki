>[!NOTE]
>This guide assumes you have the output from your previous run in the `config.yaml` output directory. 

## Creating extra plots
This is relatively simple. Update `config.yaml` to include the plots you want and re-run snakemake:
```
snakemake --configfile config.yaml --config experiment=my_experiment --executor slurm --keep-going
```
Only the new plot filenames will be missing, so Snakemake will re-use the stats tsv it made previously to generate them.

## Changing statistics
First, update `config.yaml` to include or exclude the statistics in question.

This time, you will need to delete your `mapping_stats.tsv`, since as long as it is present, Snakemake considers the rule fulfilled, even if it contains the wrong statistics.

Finally, re-run snakemake as in the previous section. If you want plots with your new statistics, don't forget to include them in the config as well.


## Adding extra parameter sets
If you want to add more data points to your plots, you can run:
```
python parameter_search.py --count 20 --append
```
This example appends 20 new parameter sets to `hash_to_parameters.tsv`, sampled in the exact same way as your existing sets. 

Now, you will need to delete your plots and your `mapping_stats.tsv` for reasons outlined in the section above. Finally, re-run snakemake. Because the files related to the old parameter sets are still present, Snakemake will conveniently only align reads for the new parameter sets. 

## Adding parameters
**First, it is reccomended that that you start with a completely fresh run if you want to add more parameters to your parameter sets.**

However, if you want to keep them on the same plots and the same `hash_to_parameters.tsv`, first edit parameter_search_config.tsv to include the new parameter. When adding names of parameters to the config file, always add to the bottom of the config to avoid confusion. Then run:
```
python parameter_search.py --count 20 --append
```
This example appends 20 new parameter sets, with each parameter sampled as specified in the config. The old parameter sets will be filled in with the default value for the new parameter.

Similarly to the above section, delete your plots and your `mapping_stats.tsv` and re-run snakemake.

>[!NOTE]
>There is currently no way to update the old parameter sets to keep their current values, but also sample the new parameter. This is being added.

>[!IMPORTANT]
>Removing a parameter from the config and appending new parameter sets will **remove that parameter from all previous sets**.



