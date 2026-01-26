`stoat vcf` takes as input a VCF file representing the variants present in a set of samples. These variants must be represented relative to the pangenome graph used by `stoat vcf`. To produce such a VCF, we recommend using the [vg snakemake pipeline](https://github.com/vgteam/vg_snakemake), specifically the [genotyping pipeline](https://github.com/vgteam/vg_snakemake?tab=readme-ov-file#genotype-variants-in-the-pangenome-from-short-reads-mapping) which takes sequencing reads as input and uses `vg giraffe` and `vg call` to map reads and genotype variants in the graph. 

### Running the vg snakemake

The easiest way to run this pipeline is to clone the repo and write a new config file for your experiment.

#### Write a [config file](https://github.com/vgteam/vg_snakemake?tab=readme-ov-file#understanding-the-config-file)

Here is an example `config.yaml` file with parameters needed by `stoat vcf`.
Other parameters may be necessary depending on your data and computing environment.
``` 
graph: 'graph_name'
gbz: "path_to_graph/graph_name.gbz"
dist: "path_to_graph/graph_name.dist"
ref_paths_list: 'reference_path_list.tsv'       # The paths in the graph to be used as references, one per line. Can be found with `vg paths -L`
gt_ref: True                                    # This ensures that the output variants match between samples
sample_tsv: 'sample_list.tsv'                   # A tsv of sample name and read file location(s). see https://github.com/vgteam/vg_snakemake?tab=readme-ov-file#input-fastqcram
gt_min_var_len: 0                               # Genotype all sizes of variants, including SNPs
```

#### Run the pipeline

The pipeline can be run as described [here](https://github.com/vgteam/vg_snakemake?tab=readme-ov-file#genotype-variants-in-the-pangenome-from-short-reads-mapping), or on an HPC as described [here](https://github.com/vgteam/vg_snakemake?tab=readme-ov-file#recommendations-to-adapt-the-workflow-to-an-hpc).


#### Merge the VCFs

The output of the pipline are individual VCF files for each sample. 
These will be placed in the `vg snakemake` directory in `path_to_vg_snakemake_dir/results/[sample_name]/[sample_name].[graph_name].gt.minlen0.vcf.gz`.

To merge the individual VCFs, first index each VCF file:

```bcftools index -f [sample_vcf]```

Then merge them, using the sample list from the config file to get all sample names:

```
bcftools merge --file-list <(tail -n +2 [sample_list] | awk  -v OFS='' '{print "path_to_vg_snakemake_dir/results/", $1, "/", $1, ".[graph_name].gt.minlen0.vcf.gz"}') -m id -Oz -o merged_vcf.vcf.gz
```
