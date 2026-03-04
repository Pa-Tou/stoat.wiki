Welcome to the STOAT wiki!

# Preparing the graphs

- [graph conversion and indexing](https://github.com/Pa-Tou/stoat/wiki/Input-graphs-and-indexes)

# Preparing the VCF for `stoat vcf`

More information about the genotyping pipeline and how to combine VCFs in the [`stoat vcf` page](https://github.com/Pa-Tou/stoat/wiki/stoat-vcf#genotyping-pipeline).

# Subcommands

1. Retrieve snarl genotypes
    - [`stoat vcf`](https://github.com/Pa-Tou/stoat/wiki/stoat-vcf) from a VCF
    - [`stoat graph`](https://github.com/Pa-Tou/stoat/wiki/stoat-graph) from the graph's embedded paths.
1. Test for association: [`stoat test`](https://github.com/Pa-Tou/stoat/wiki/stoat-test)
1. Post-processing
    - [`stoat BHcorrect`](https://github.com/Pa-Tou/stoat/wiki/stoat-BHcorrect) corrects for multiple testing using Benjamini-Hochberg.
    - `stoat change-ref` changes the reference paths used in STOAT's output without having to rerun genotyping and testing.

# Next?

- Page explaining the netgraph representation and how we write allele traversal through netgraphs.
- FAQ? 
    - Difference between `stoat graph` and `stoat vcf`.
    - Using other snarl definitions.
    - Using other pangenome genotypers.
