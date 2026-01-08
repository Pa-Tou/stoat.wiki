The `stoat graph` subcommand performs association tests on the haplotype paths of a graph.
The input is a variation graph with haplotype paths and a set of samples of interest.
Within each snarl, paths are partitioned based on the walk they take through the snarl.
The set of path partitions and the set of samples of interest are tested to see if there is a significant association.


### Preparing the graph

`stoat graph` takes as input a variation graph and a [distance index](https://github.com/vgteam/vg/wiki/Index-Types#distance-index).
The variation graph can be in `.hg`, `.pg`, or `.gbz` format (from [libbdsg](https://github.com/vgteam/libbdsg) and [gbwtgraph](https://github.com/jltsiren/gbwtgraph)).
A graph in `.gfa` format can be converted to `.gbz` format and indexed using the script `convert_and_index_gfa.sh`. 

```bash
./scripts/convert_and_index_gfa.sh <input_graph_base> <output_graph_base> <reference_sample>
```

The input `graph_base` should not include the extension `.gfa`.
`reference_sample` is used to specify which paths to use as reference paths, if they are not already present as reference-sense paths in the graph.
It must match the sample/locus of one or more paths in the graph (See the [vg wiki](https://github.com/vgteam/vg/wiki/Path-Metadata-Model)). 


### Running `stoat graph`

The base command for finding associated snarls is:
```bash
stoat graph --graph <graph.hg> --distance-index <graph.dist> --binary-pheno <sample phenotype file>  
```

<sample phenotype file> is a TSV file with the header "FID IID PHENO". FID=Family ID, IDD=Sample ID, PHENO=Phenotype (1 or 2).
The sample names must match the sample of a path in the graph.
These can be found with `vg paths -M -x [graph]`.
Note that for generic-sense paths, the sample name may be in the `LOCUS` field. 

### Options

- `--test` 

  There are currently two methods for testing snarls in a graph

  - `exact`: A snarl passes the test if the paths going through it segregate exactly according to the samples provided. That is, all samples of interest take the same walk through the snarl and no other sample takes this walk.
  - `chi2`: Chi2 (or Fisher's) test is done to determine association with the paths each sample takes.

- `--output-format`
  
  The output format can be specified with `--output-format (tsv / fasta)`.
  
  - The tsv output contains one locus per line. The format is the same as [stoat vcf](https://github.com/Pa-Tou/stoat/wiki/stoat-vcf#output)
  
  - The fasta output produces a sequence for each path in each snarl.
    The description line is formatted:
  
    ```
    >snarl_name|sample_coordinates|reference_coordinates
    ```
    
    The snarl name is formatted `snarl:start_id-end_id` and the sample and reference coordinates are formatted `path_name:start_offset-end_offset`.
    As with the tsv output, the reference coordinates use the real reference if possible, and any path if not.
    If a snarl is not traversed by the reference path, then the reference coordinates will be for the lowest ancestor of the snarl traversed by the reference.


- `--reference-chrs`

    If there isn't a reference-sense path in the graph, the reference paths specified by `--reference-chrs` will be used. Note that these paths must be `REFERENCE`- or `GENERIC`-sense paths (See [Input graphs and indexes](https://github.com/Pa-Tou/stoat/wiki/Input-graphs-and-indexes)).
    If there is no reference-sense path and `--reference-chrs` was not given, or if the reference did not traverse the variant, then any path that traversed the variant may be used as `reference`. 