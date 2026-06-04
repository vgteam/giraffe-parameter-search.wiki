### Snakefiles are made up of rules
[Snakemake](https://snakemake.readthedocs.io/en/stable/tutorial/basics.html) is a python package that lets you create workflows with standardized "rules", or functions that are called automatically when their output files are needed.

At this point, you should know that the workflow in this repo is used to get performance statistics for many different sets of vg giraffe parameters at once. Below is a basic example of a Snakemake rule, the `vg_filter` rule from the main Snakefile.

```
rule vg_filter:
    """
    Run vg filter on compared alignment gam files.
    This generates:
        - a tsv with name, score, correctness, softclip_total, identity, mapping_quality, and length used in stats_tsv
    """
    input: 
        gam = "{output}/results/{experiment}/compared/{tech}.{sample}.{subset}.sim.{param_set}.compared.gam"
    output:
        tsv = "{output}/results/{experiment}/{param_set}/{tech}.{sample}.{subset}.{param_set}.vg_filter_stats.tsv"
    threads: 1
    resources:
        mem_mb=2000,
        runtime=100,
        slurm_partition=choose_partition(100)
    shell:
        "vg filter -t {threads} -T \"name;score;correctness;softclip_total;identity;mapping_quality;length\" {input.gam} > {output.tsv}" 

```
This rule calls vg filter on a an input gam file, and generates an output tsv. Note that the rule expects a gam file input named under a specific format, and the output tsv's file path uses the same bracketed variables ("wildcards"). The `shell` section of the rule (`run` when including Python code) is the action performed by the rule. 

### Wildcards are anonymous variables  

When the Snakefile is run, the `{wildcards}` will be replaced by whatever names are specified in the config file. For example, if you run an experiment where your config says `tech: hifi`, then all instances of `{tech}` will be replaced by `hifi`. For wildcards like `{param_set}`, where there is a list of different parameter sets, Snakemake will automatically create multiple instances of the rule, one for each parameter set.


### Input dependecies determine what rules are run
Snakemake works backwards to generate its to-do list (the DAG), so it will start from a `rule all` whose output consists of the final output files. Snakemake will then look for the rules that generate those files, and if they are missing _their_ input files, Snakemake will look for yet another set of rules. 

While the Snakefile rules have been written in order of execution, Snakemake reads the rules from the bottom up.

## How to run it

See the [[Step-by-step Guide]].