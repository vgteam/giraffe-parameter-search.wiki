## Snakefile config structure

### Global

**General**
* `reads_dir`: currently only matters as a directory containing fastq files for the `find_fastq` function. Needs to be organized in a specific way for `find_fastq` to work as-is. See the `reference` parameter under Experiments. 
* `temp_dir`: directory for tempfiles created by Snakemake
* `params_file`: name of the tsv with parameter hashes and values. 
* `output`: directory where `results` should be generated.
* `mapper`: currently does nothing, but may be relevant in the future.

**Results**
* `included_statistics`: which statistics out of `supported_statistics` in the Snakefile should be tracked. `all` tracks all.
* `excluded_statistics`: useful if you include `all` but want to ignore one or two.
* `desired_2d_graphs`: which statistics out of `included` should be used to make 2d scatter plots (stat vs parameter, automatically per parameter).
* `desired_3d_graphs`: which statistics should be used to make 3d scatter plots (stat vs stat vs parameter, automatically per parameter). Please write these as lists with TWO stat name entries.

### Experiments
There are preset experiments for mapping hifi and r10y2025 read sets of sizes 1k, 10k, 100k, and 1m.

* `map_custom`: the name, called when running snakemake.
* `reference`: (optional) include a custom reference path instead of using the built in `find_fastq` function.
* `gbz_graph`: file path, used for `vg giraffe` command
* `distance_index`: file path, used for `vg giraffe` command
* `minimizer_index`: file path, used for `vg giraffe` command
* `zipfile`: file path, used for `vg giraffe` command
* `sample`: only used for record-keeping in filenames and manifest.
* `tech`: used for determining amount of memory necessary for mapping in the `auto_mapping_memory` function, as well as `find_fastq`.
* `subset`: same as `tech`.
* `preset`: addded as the parameter preset flag when running `vg giraffe`.

### To add a custom experiment:
Simply follow the formatting for the other named experiments and specify it with `--config experiment=my_experiment` when running snakemake.

