Welcome to the STOAT wiki!

# Installation

STOAT can be installed on **Linux** or **macOS**. Follow the appropriate guide below to install the required dependencies and build STOAT:

* [[Linux installation](https://github.com/Pa-Tou/stoat/wiki/Installation-on-Linux)](https://github.com/Pa-Tou/stoat/wiki/Installation-on-Linux)
* [[macOS installation](https://github.com/Pa-Tou/stoat/wiki/Installation-on-macOS)](https://github.com/Pa-Tou/stoat/wiki/Installation-on-macOS)

# Preparing the graphs

**NOTE**: STOAT does not support distance indexes built with versions of vg more recent than v1.69.0

- [graph conversion and indexing](https://github.com/Pa-Tou/stoat/wiki/Input-graphs-and-indexes)
- [generating the VCF input for `stoat vcf`](https://github.com/Pa-Tou/stoat/wiki/Generating-the-VCF-input-for-%60stoat-vcf%60)

# Subcommands

1. Retrieve snarl genotypes
    - [`stoat vcf`](https://github.com/Pa-Tou/stoat/wiki/stoat-vcf) from a VCF
    - [`stoat graph`](https://github.com/Pa-Tou/stoat/wiki/stoat-graph) from the graph's embedded paths.
1. Test for association: [`stoat test`](https://github.com/Pa-Tou/stoat/wiki/stoat-test)
1. Post-processing
    - [`stoat BHcorrect`](https://github.com/Pa-Tou/stoat/wiki/stoat-BHcorrect) corrects for multiple testing using Benjamini-Hochberg.
    - [`stoat change-ref`](https://github.com/Pa-Tou/stoat/wiki/stoat-change%E2%80%90ref) changes the reference paths used in STOAT's output without having to rerun genotyping and testing.

# Next?

- Page explaining the netgraph representation and how we write allele traversal through netgraphs.
- FAQ? 
    - Difference between `stoat graph` and `stoat vcf`.
    - Using other snarl definitions.
    - Using other pangenome genotypers.
