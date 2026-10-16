## 0. Environment setup

Clone this repo into your directory with:
```
git clone https://github.com/vgteam/giraffe-parameter-search
```
Make sure you have [a recent installation of vg](https://github.com/vgteam/vg#installation) and the dependencies listed in the README.

## 1. Generating parameter sets to test

A list of all vg giraffe parameters and presets can be found [here](https://github.com/vgteam/vg/blob/master/src/subcommand/giraffe_main.cpp). Your parameters and how you want to sample them are specified in the `parameter_search_config` tsv. 

This config file has columns for:
* `#name`: exact parameter name
* `type`: int or float, depending on how the parameter is described in vg giraffe code
* `min_val` and `max_val`: the bounds that you want your values to fall within
* `default`: the default value described in vg giraffe. This is useful if you want to run a benchmark with default values.
* `sampling_strategy`: what type of distribution the values should be sampled from. See `parameter_search.py` for options.
* `mean`: (this column is optional) specifies a mean when sampling from a normal-type distribution. `mean=default` if blank.

Once your config is set up, you need to generate `hash_to_parameters.tsv`. This file stores the names, values, and hashes for each parameter set being used to align reads, and is referenced by the Snakefile. Do this by running:
```
python3 parameter_search.py --count 16 --benchmark-default
```
This generates `count` parameter sets where each parameter is sampled randomly from the distribution specified in the config.


## 2. Setting up the config

> [!TIP]
> For more information on config parameters and to set up a custom experiment, see [[Custom Experiments]].

Parameters related to read sets and results are specified in `config.yaml`, the configuration for the main Snakefile. This file has two types of parameters: global and experiment-specific. Experiment-specific parameters are indented under experiment names, like `map_hifi_1k`. The experiments are essentially presets of parameters that are **unlikely to change**, sorted based on `tech` (whether the reads are from PacBio HiFi or Oxford Nanopore R10) and `subset` (read set size). The name of the experiment being used is specified when running `snakemake`. Having preset experiments make it easy for new users to do parameter searching.

### Global parameters to edit:
* Where you want your output to be stored (`output`)
* What statistics you want to track (`included_statistics, excluded_statistics`)
* What kind of plots you want and what statistics to plot (`desired_2d_graphs, desired_3d_graphs`)
* Read the comments in config.yaml for more information!

Do **NOT** change the reads_dir, params_file, or experiments unless you know what you are doing.


## 3. Running snakemake


* When running `snakemake` in the command line, the file named `Snakefile` will be selected by default.
* Pass in the config with wildcard information with the `--configfile` flag.
* Specify your experiment with the `--config experiment=` flag.
* Use the `--keep-going` flag so any failed jobs or missing files are re-run/created. 
* Use the `--jobs` flag to specify the maximum number of parallel jobs

> [!CAUTION] 
> Never run large jobs on the login node. Use `--executor slurm` so that the resource allocations listed under each rule are used to create Slurm jobs.

```
snakemake --configfile config.yaml --config experiment=map_hifi_10k --executor slurm --keep-going --jobs 16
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