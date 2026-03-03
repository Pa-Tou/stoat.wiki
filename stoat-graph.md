The `stoat graph` subcommand retrieves the genotypes of the haplotype paths of a graph, for each snarl in the pangenome
The input is a variation graph with haplotype paths.
Within each snarl, paths are partitioned based on the walk they take through the snarl.

After running `stoat graph`, see [how to run `stoat test`](https://github.com/Pa-Tou/stoat/wiki/stoat-test) to perform the test between snarls and a phenotype.

## Preparing the graph

`stoat graph` takes as input a variation graph and a [distance index](https://github.com/vgteam/vg/wiki/Index-Types#distance-index).
The variation graph can be in `.hg`, `.pg`, or `.gbz` format (from [libbdsg](https://github.com/vgteam/libbdsg) and [gbwtgraph](https://github.com/jltsiren/gbwtgraph)).
A graph in `.gfa` format can be converted to `.gbz` format and indexed using the script `convert_and_index_gfa.sh`. 

```bash
./scripts/convert_and_index_gfa.sh <input_graph_base> <output_graph_base> <reference_sample>
```

The input `graph_base` should not include the extension `.gfa`.
`reference_sample` is used to specify which paths to use as reference paths, if they are not already present as reference-sense paths in the graph.
It must match the sample/locus of one or more paths in the graph (See the [vg wiki](https://github.com/vgteam/vg/wiki/Path-Metadata-Model)). 

## Running `stoat graph`

The base command for retrieving the snarls genotypes is:

```bash
stoat graph --graph <graph.hg> --distance-index <graph.dist> -o <output_directory>
```

### Reference paths

If there isn't a reference-sense path in the graph, the reference paths specified by `--reference-chrs` will be used. 
If there is no reference-sense path and `--reference-chrs` was not given, or if the reference did not traverse the variant, then any sample that traversed the variant may be used as reference path. 

## Output

The tsv output contains one locus per line. 
It is the same format as [stoat vcf](https://github.com/Pa-Tou/stoat/wiki/stoat-vcf#output).

### `stoat graph` full list of arguments

```
usage: stoat graph -g [graph] -d [distance index] [options]
Retrieves snarl genotypes based on the haplotype paths present in the graph

input:
  -g, --graph FILE                   Use this graph (only hash graph works for now) (required)
  -d, --distance-index FILE          Use this distance index (required if -s is not given)

output:
  -o, --output DIR                   Output directory name [stoat_output]
  -L, --allele-lengths               Find the lengths of alleles (they will be NA without this flag). This makes stoat slow.
  -u, --no-bgzip                     Don't compress the output file with bgzip

options:
  -t, --threads N                    Number of threads to use
  -V, --verbose INT                  Verbosity level (0=error, 1=warn, 2=info, 3=debug, 4=trace)
  -l, --allele-size-limit INT        Don't report variants smaller than this [0]
  -r, --reference-chrs FILE          Path to the chromosome reference file, one path name per line. These paths must be REFERENCE- or GENERIC-sense paths (check with vg paths -M).
                                     If not given, use any reference-sense paths in the graph as the references
  -h, --help                         Print this help message
```
