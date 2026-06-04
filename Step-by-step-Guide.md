## 0. Environment setup


## 1. Generating parameter sets to test

## 2. Setting up the config

> [!TIP]
> To set up a custom experiment, see [[Custom Experiments]].



## 3. Running snakemake


* When running `snakemake` in the command line, the file named `Snakefile` will be selected by default.
* Pass in the config with wildcard information with the `--configfile `flag.
* Use the `--keep-going` flag so any failed jobs or missing files are re-run/created. 

> [!CAUTION] 
> When working on a computer cluster, never run large jobs on the login node. For the Genomics Institute cluster, use `--executor slurm` to so that the resource allocations listed under each rule are used to create Slurm jobs.

```
snakemake --configfile config.yaml --executor slurm --keep-going
```

## 4. Getting Results

When running on the cluster, small read sets like 1k and 10k with <50 parameter sets will usually take 30 minutes or less, while running 20 parameter sets on 1 million reads can take an hour or more. However, overall time depends on the resources available. 

To check on your jobs, you can use:
```
# prints out a list of all jobs queued by the user, and if they are pending or running
squeue -u username
```
Also refer to the [Slurm Quick Reference Guide](https://giwiki.gi.ucsc.edu/index.php?title=Quick_Reference_Guide.).

### Finally...
Congratulations, you have your plots and tsv of mapping performance statistics, located in `{output}/results`!

But what if you want to [[Add Extra Stats or Plots]] after the fact?