Welcome to the STOAT wiki!

# Installation

STOAT can be installed on **Linux** or **macOS**. Follow the appropriate guide below to install the required dependencies and build STOAT:

**NOTE**: STOAT does not support static compilation (for now).

* [Linux & macOS installation](https://github.com/Pa-Tou/stoat/wiki/Installation-(Linux-&-MacOS))

# Preparing the graphs

**NOTE**: STOAT does not support distance indexes built with versions of vg more recent than v1.69.0

- [graph conversion and indexing](https://github.com/Pa-Tou/stoat/wiki/Input-graphs-and-indexes)
- [generating the VCF input for `stoat vcf`](https://github.com/Pa-Tou/stoat/wiki/Generating-the-VCF-input-for-%60stoat-vcf%60)

# Subcommands

1. Retrieve snarl genotypes.
    - [`stoat graph`](https://github.com/Pa-Tou/stoat/wiki/stoat-graph) from the graph's embedded paths.
      - input: graph and indexes
      - output: [snarl_genotypes.tsv.gz](https://github.com/Pa-Tou/stoat/wiki/Snarl-data-file-format)
    - [`stoat vcf`](https://github.com/Pa-Tou/stoat/wiki/stoat-vcf) from a VCF
      - input: VCF, graph, and indexes
      - intermediate file: [snarl_info.tsv.gz](https://github.com/Pa-Tou/stoat/wiki/Snarl-data-file-format)
      - output: [snarl_genotypes.tsv.gz](https://github.com/Pa-Tou/stoat/wiki/Snarl-data-file-format)
1. Test for association
    - [`stoat test`](https://github.com/Pa-Tou/stoat/wiki/stoat-test)
      - input: [snarl_genotypes.tsv.gz](https://github.com/Pa-Tou/stoat/wiki/Snarl-data-file-format)
      - output: [stoat.assoc.pvalues.tsv.gz](https://github.com/Pa-Tou/stoat/wiki/Test-output-format)
1. Post-processing
    - [`stoat BHcorrect`](https://github.com/Pa-Tou/stoat/wiki/stoat-BHcorrect) corrects for multiple testing using Benjamini-Hochberg.
    - [`stoat change-ref`](https://github.com/Pa-Tou/stoat/wiki/stoat-change%E2%80%90ref) changes the reference paths used in STOAT's output without having to rerun genotyping and testing.


# Understanding the code
- [Variation graph and snarls background](https://github.com/vgteam/vg/wiki#understanding-our-data-formats)
- [Code overview](https://github.com/Pa-Tou/stoat/wiki/Code-overview)
- [Using the GBWT and r-index](https://github.com/Pa-Tou/stoat/wiki/Using-the-GBWT-in-stoat)

# Next?

- Page explaining the netgraph representation and how we write allele traversal through netgraphs.
- FAQ? 
    - Difference between `stoat graph` and `stoat vcf`.
    - Using other snarl definitions.
    - Using other pangenome genotypers.
