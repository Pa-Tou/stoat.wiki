This page goes through the broad steps of the pipeline and where the code can be found. Note that some of the line numbers of the links may be a bit off but they all point to the correct file so there should be enough context to figure out what they're supposed to be pointing at. The general workflow of the pipeline is to run either `stoat graph` or `stoat vcf` to produce an intermediate genotype file, then run `stoat test` to do the statistics on it.

# Important classes
- [SnarlDataCollection](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.hpp#L12-L31): used to store per-snarl information.
  - Internally, the SnarlDataCollection stores per-snarl information as a [`snarl_info_internal_t`](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.hpp#L134-L151). It exposes to the user a [`snarl_info_t`](https://github.com/Pa-Tou/stoat/blob/main/src/types_and_structs.hpp#L233-L235) when [accessing snarls](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.hpp#L86-L94).
  - Information is added to the SnarlDataCollection using [`SnarlDataCollection.fill_in_snarl_info()`](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.hpp#L42-L58) which will go through all snarls in the snarl tree and call the user-provided functions to find the user-specified information about each snarl. Since different use cases require different information (alleles, genotypes, walks, sequences), this function takes several bools to specify which information should be filled in and in which order, and the user provides functions to find this information given a snarl. The class provides some default functions that can be used as input to `fill_in_snarl_info()`
  - The information stored in the SnarlDataCollection can be written to a file using [`write_snarl_data_collection()`](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.hpp#L97) and loaded from a file using [`load_snarl_data_collection()`](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.hpp#L102).
- [VCFParser](https://github.com/Pa-Tou/stoat/blob/main/src/vcf_parser.hpp): parse a VCF and optionally [resolve](https://github.com/Pa-Tou/stoat/blob/main/src/vcf_parser.hpp#L103-L116) conflicting calls.
- [EdgeBySampleMatrix](https://github.com/Pa-Tou/stoat/blob/main/src/matrix.hpp): used to keep track of which edges in the graph are traversed by which samples, according to the VCF. Can be queried to find which samples are on a given path.
- [FeatureBySampleTable](https://github.com/Pa-Tou/stoat/blob/main/src/feature_tables.hpp#L14-L48): generic class for storing per-sample information
   - [BinaryPhenotypeTable](https://github.com/Pa-Tou/stoat/blob/main/src/feature_tables.hpp#L99)
   - [QuantitativePhenotypeTable](https://github.com/Pa-Tou/stoat/blob/main/src/feature_tables.hpp#L100)
   - [GenotypeTable](https://github.com/Pa-Tou/stoat/blob/main/src/feature_tables.hpp#L179-L188)
   - [CovariateTable](https://github.com/Pa-Tou/stoat/blob/main/src/feature_tables.hpp#L150)
   - [GeneExpressionTable](https://github.com/Pa-Tou/stoat/blob/main/src/feature_tables.hpp#L161-L163)
- [PathTraversal](https://github.com/Pa-Tou/stoat/blob/main/src/types_and_structs.hpp#L73-L74): represents a path through the graph/netgraph. Contains the walk and the minimum and maximum lengths of the path (the length could be different depending on paths through nested snarls).
- [SnarlAnalyzer](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_analyzer.hpp): put all the data together and test it
- Classes for doing statistics
  - [FisherChi2](https://github.com/Pa-Tou/stoat/blob/main/src/stats_test.hpp#L30)
  - [LinearRegression](https://github.com/Pa-Tou/stoat/blob/main/src/stats_test.hpp#L64)
  - [LogisticRegression](https://github.com/Pa-Tou/stoat/blob/main/src/stats_test.hpp#L73)
- [Writer](https://github.com/Pa-Tou/stoat/blob/main/src/writer.hpp): Write the output
- [snarl traversals](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_traversals.hpp): This isn't actually a class but I put the code for finding walks through snarls here.
  - There are two functions here, one for finding all possible walks through the snarl's netgraph and one that follows paths in the GBWT to only find walks supported by haplotype paths.
- [SnarlCoordinates](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_coordinates.hpp): Hold information for finding the reference coordinates of snarls

# Subcommand workflow

## [`stoat graph`](https://github.com/Pa-Tou/stoat/blob/main/src/subcommand/graph.cpp)

`stoat graph` takes as input a graph with embedded haplotypes and fills in a SnarlDataCollection by calling `fill_in_snarl_info()`. For each snarl, this partitions the haplotype paths based on the walk they take through the snarl's netgraph then (optionally) finds the actual walks of each allele. It then writes an intermediate snarl file containing the genotype for each embedded path.

There are two methods for partitioning paths in snarls.
- [`partition_embedded_paths_in_snarl()`](https://github.com/Pa-Tou/stoat/blob/main/src/path_partitioner.hpp#L18-L24): partition paths by the set of edges that they include, taking into account the number and ordering of edges leaving the same node. The walks can then be found using [`get_walks_from_alleles()`](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.hpp#L116-L120)
- [`partition_embedded_paths_in_snarl_with_gbwt()`](https://github.com/Pa-Tou/stoat/blob/main/src/path_partitioner.hpp#L30-39): partition paths by tracing their walks through the snarl netgraph. Since the walks will be found during this process, there is no extra step to find the walks, they are just saved as the snarl collection gets filled in. This is faster than the other method when using a gbwt/r-index due to the cost of certain operations using a gbwt. 

## [`stoat vcf`](https://github.com/Pa-Tou/stoat/blob/main/src/subcommand/vcf.cpp)

`stoat vcf` runs through the snarls twice: [once](https://github.com/Pa-Tou/stoat/blob/main/src/subcommand/vcf.cpp#L211) to find all possible paths through every snarl (the potential alleles), and a [second time](https://github.com/Pa-Tou/stoat/blob/main/src/subcommand/vcf.cpp#L348) to match the samples in the VCF to the alleles found in the snarls. An intermediate snarl file can be written after each of these steps. The general algorithm is:
1. Fill in the `SnarlDataCollection` with all possible walks through each snarl netgraph (the alleles for the snarl). This is done using the [`get_all_(haplotype_)walks_through_snarl()`](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_traversals.hpp#L14-L26) function. The intermediate snarls file can be written here containing the walks but not genotypes.
2. Find the genotypes of samples in the VCF by calling [`genotype_snarls_by_chr_from_vcf()`](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.hpp#L122-L126). Per chromosome (or potentially chunk of VCF, as long as chunks are non-overlapping along the top-level chain), this does: 
   1. Parse the VCF with a [`VCFParser`](https://github.com/Pa-Tou/stoat/blob/main/src/vcf_parser.hpp#L40-L48), optionally [resolving](https://github.com/Pa-Tou/stoat/blob/main/src/vcf_parser.hpp#L103-L116) contradictions in the calls. 
   2. Build an [`EdgeBySampleMatrix`](https://github.com/Pa-Tou/stoat/blob/main/src/matrix.hpp#L21-L24) for the chromosome. For each sample, the matrix stores a boolean for whether or not the sample traverses each edge. The edges found from the VCF are added to the `EdgeBySampleMatrix` by calling [`load_vcf_chunk()`](https://github.com/Pa-Tou/stoat/blob/main/src/matrix.hpp#L53-L55).
    3. Assign an allele to each sample by calling [`add_alleles_by_sample()`](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.hpp#L72-L80) with a [function](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_data_collection.cpp#L457-L469) that matches the alleles found in step 1 with the sample's path stored in the edge matrix.
3. Write the SnarlDataCollection to an intermediate file containing genotypes.

## [`stoat test`](https://github.com/Pa-Tou/stoat/blob/main/src/subcommand/test.cpp)

This is where all the statistics happens. It takes as input a phenotype file and the intermediate genotype file from either `stoat graph` or `stoat vcf`.
1. The genotypes file is [loaded](https://github.com/Pa-Tou/stoat/blob/main/src/subcommand/test.cpp#L212) as a `SnarlDataCollection`
2. The phenotype file is [loaded](https://github.com/Pa-Tou/stoat/blob/main/src/subcommand/test.cpp#L235) as the appropriate type of [`FeatureBySampleTable`](https://github.com/Pa-Tou/stoat/blob/main/src/feature_tables.hpp)
3. A [`SnarlAnalyzer`](https://github.com/Pa-Tou/stoat/blob/main/src/snarl_analyzer.hpp#L14) puts all the data together with some additional [stats functions](https://github.com/Pa-Tou/stoat/blob/main/src/stats_test.hpp) and does statistics.
4. The final output is written using a [`Writer`](https://github.com/Pa-Tou/stoat/blob/main/src/writer.hpp#L20)

# Common utilities
- [types_and_structs.hpp](https://github.com/Pa-Tou/stoat/blob/main/src/types_and_structs.hpp)
- [utils.hpp](https://github.com/Pa-Tou/stoat/blob/main/src/utils.hpp)