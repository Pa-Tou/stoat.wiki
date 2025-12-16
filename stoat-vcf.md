
## Input files

- Pangenome/snarl information. Either:
    - graph & distance index: Pangenome graph file, formats accepted: .pg, .hg, .gg, .gbz. The distance index is generated from this Pangenome graph file with the command: `vg index -j`, format: .dist.
    - preprocessed snarl information: TSV output from `stoat vcf -g GRAPH -d DIST` (see [Preprocessing snarls](#preprocessing-snarls) below).
- Genotypes across samples: a VCF file with the output of `vg call` merged across all samples with `bcftools merge -m id -Oz -o test`. See [Genotyping pipeline](#genotyping-pipeline). VCF or gzipped VCF accepted.
- Phenotype information: TSV file with the phenotype for all samples. Must have two columns names *SAMPLE* and *PHENO*. Binary phenotypes must be *0* or *1*. Quantitative phenotypes cen be provided too.

Optional input files: 

- Covariate: TSV file with covariates to include in the model. Must have a *SAMPLE* column. Other columns must match the names specified with `-C`/`--covar-name`.
- Reference chromosomes: text file listing which reference chromosomes to use. 

For an expression QTL search, two inputs are given:

- Gene expression: a TSV with a column *gene_name* and then one column per sample. Each row then have the gene expression across samples
- Gene position: a TSV File containing the following columns: *gene_name*, *chr*, *start*, *end*.


### Examples

VCF file:

```
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	samp_g0_0	samp_g0_10	samp_g0_11
Chr1	411	>1>9	CGATTATGGA	C,CGATTA,CGATT,CGA	396.121	PASS	LV=0;DP=1241;AT=>1>2>4>5>6>8>9,>1>9,>1>2>3>5>6>8>9,>1>2>3>5>7>8>9,>1>2>4>5>7>8>9	GT	./1	0/2	1/3
```

Phenotype TSV file (binary):

```
SAMPLE	PHENO
samp_g0_0	0
samp_g0_1	1
```

Reference chromosome TXT file:

```
Chr1
Chr2
Chr3
```

Note: use `vg paths -x <pg.full.pg> -L` to list the names of all paths that you can then filter to keep those to use as reference. 
If no chromosome file is provided, STOAT will look for reference paths (those can be listed with `vg paths -R -Lx <pg.full.pg>`).

Covariate TSV file: 
```
SAMPLE	SEX	CP1	CP2	CP42
samp_g0_0	1	1.2	562.25	42.25
samp_g0_1	0	5.2	359.25	65.24
```

Gene expression TSV file: 
```
gene_name	samp_0	samp_1	samp_2
gene_0	12.708787454384092	7.945852683899044	9.883989099424033
gene_1	11.130996245885658	6.959378045490106	8.656895550024407
gene_2	6.369384603977239	3.982299014123415	4.953653385243532
```

Gene position TSV file:
```
gene_name	chr	start	end
gene_0	ref	0	10000
gene_1	ref	100	10100
gene_2	ref	200	10200
```

### Genotyping pipeline

The VCF provided with `-v`/`--vcf` contains the genotypes predicted by `vg call` across all samples. 
The pipeline to produce a VCF from sequences reads follows the typical mapping+calling approach.
It has been packaged in a Snakemake workflow, see the [vg snakemake pipeline](https://github.com/vgteam/vg_snakemake).

Briefly, reads are mapped with `vg giraffe`, the coverage is computed with `vg pack`, and genotypes are predicted with `vg call`.
Minimal commands would look like:

```
vg giraffe -Z graph.gbz -t {threads} -f sampleXXX.R1.fq.gz -f sampleXXX.R2.fq.gz -o gaf | gzip > sampleXXX.reads.gaf.gz
vg pack -x graph.gbz -g sampleXXX.reads.gaf.gz -Q 5 -t {threads} -o sampleXXX.cov.pack
vg call -t {threads} -k sampleXXX.cov.pack -aA -s sampleXXX -z graph.gbz | bgzip > sampleXXX.vgcall.vcf.gz
```

## Usage

### Preprocessing snarls

Snarls can be listed and prepared in advance. 
This is done once per pangenome.
To prepare this TSV file, run `stoat vcf` with only the pangenome and distance index files:

```bash
stoat vcf -g <graph.pg> -d <graph.dist> -o <output_directory>
```

This will produce two files in the specified output directory:

- `snarl_info.tsv` lists all the snarls that can be tested, with information about its alleles, position, etc.
- `excluded_snarls.tsv` lists all the snarls that were excluded because too complex (too many children, alleles too long).

### Test all snarls

If the snarls were preprocessed (see above), run:

```bash
stoat vcf -s <snarl_info.tsv> -v <genotypes.vcf.gz> -b <phenotype.tsv> --chr <ref_paths.txt> -o <output directory>
```

Otherwise, just provide the pangenome and distance index:

```bash
stoat vcf -g <graph.pg> -d <graph.dist> -v <genotypes.vcf.gz> -b <phenotype.tsv> --chr <ref_paths.txt> -o <output directory>
```

If the phenotype is quantitative, run:

```bash
stoat vcf -p <graph.pg> -d <graph.dist> -v <genotypes.vcf.gz> -q <phenotype.tsv> --chr <ref_paths.tsv> -o <output directory>
```

### `stoat vcf` arguments

```text
  -g, --graph FILE                Path to the graph file (only Packed Graph works for now)
  -d, --dist FILE                 Path to the distance index file
  -v, --vcf FILE                  Path to the VCF file
  -s, --snarl FILE                Path to the snarl file
  -r, --chr FILE                  Path to the chromosome reference file
  -b, --binary FILE               Path to the binary phenotype group file
  -q, --quantitative FILE         Path to the quantitative phenotype file
  -e, --gene-expression FILE      Path to the gene expression file (for eQTL analysis)
  -c, --covariate FILE            Path to the covariate file
  -C, --covar-name NAME           Covariate column name(s) used for GWAS
  -G, --gaf                       Generate a GAF file with the GWAS results
  -I, --min-individuals INT       Minimum number of individuals per snarl [0]
  -i, --children INT              Max number of children per snarl in decomposition [50]
  -y, --cycle INT                 Max number of authorized cycles in snarl decomposition [1]
  -l, --path-length INT           Max number of nodes in paths during snarl decomposition [50]
  -P, --gene-position FILE        Path to the gene position file
  -w, --max-gene-distance INT     Include snarls up to this distance from the gene when looking for eQTLs [1000000]
  -M, --maf FLOAT                 Minimum allele frequency threshold [0.05]
  -t, --threads INT               Number of threads to use [1]
  -V, --verbose INT               Verbosity level (0=error, 1=warn, 2=info, 3=debug, 4=trace) [2]
  -o, --output FILE               Output directory name
  -h, --help                      Print this help message
```

## Output

Files are written in the output directory specified with `-o`.
This directory will be created if necessary.

If only given pangenome indices (`-p` and `-d`), `stoat vcf` will prepare a set of snarl to test (see [Preprocessing snarls](#preprocessing-snarls) below). 
The selected snarl and the relevant info will be written in `<OUTPUT_DIR>/snarl_info.tsv`.
The set of snarls that were excluded, because too complex, are written in `<OUTPUT_DIR>/excluded_snarls.tsv`.

The log will also be saved in `<OUTPUT_DIR>/stoat.log`.

The main output file is a TSV with the pvalues of each snarl in `<OUTPUT_DIR>/stoat.assoc.pvalues.tsv`.
It contains the following columns:

- **CHR**: chromosome name
- **START_POS**/**END_POS**: start/end position of the snarl. If it's a nested snarl not on the reference, this will be the coordinates of the first parent snarl on the reference.
- **SNARL**: identifier for the snarl
- **PATH_LENGTHS**: comma separated list of the lengths of each allele. For complex variants (which contain nested variants), there could be multiple possible lengths so they are represented as a range (min/max). A SNP will appear as 1,1[,1...]. A simple INDEL will have one zero-length allele and the other non-zero.
- **P**/**P_FISHER**/**P_CHI2**: P-values calculated using the linear regression (quantitative analysis), Fisher's exact test (binary analysis), or the Chi-squared test (binary analysis)
- **R2**: R-squared value, proportion of variance explained by the model (quantitative analysis)
- **ALLELE_PATHS**: for each allele, how many samples take this allele. Comma separated list. (quantitative analysis).
- **GROUP_PATHS** encodes the allele distribution across binary phenotype groups for each path in a snarl. Each entry is formatted as `X:Y,X':Y',...` where `X:Y` represents one path, with `X` being the count of samples in group 0 and `Y` in group 1. Commas separate multiple paths within the same snarl. 
- **DEPTH**: how deeply nested is the variant? 1 for top-level variant, 2 for nested within a top-level variant, etc.

### Example of an output file

Example of the output for a binary phenotype (provided with `-b`):

```bash
#CHR	START_POS	END_POS	SNARL	PATH_LENGTHS	P_FISHER	P_CHI2	GROUP_PATHS	DEPTH
ref	247411	247411	4271_4260	0,616	0.368	0.3172	107:97,93:103	1
ref	247411	247411	4270_4267	1,1	0.1532	0.1447	14:24,79:79	2
```

Example of the output for a quantitative phenotype (`-q` option):

```bash
#CHR	START_POS	END_POS	SNARL	PATH_LENGTHS	P	RSQUARE	ALLELE_PATHS	DEPTH
ref	244656	244796	4238_4236	0,140	0.5142	2.1519e-03	22,378	1
ref	244553	244553	4236_4234	0,182	0.7975	3.3338e-04	348,52	1
```

Example of the output for an eQTL analysis (`-e` option):

```bash
#CHR	START_POS	END_POS	SNARL	PATH_LENGTHS	GENE	P	RSQUARE	ALLELE_PATHS	DEPTH
1	100000	100001	2_5	1,1	gene_80	0.2039	8.1409e-03	201,199	1
```

## Visualization

### Visualizing the association genotype(s) vs phenotype

#### Binary phenotype

For binary phenotype, the *GROUP_PATHS* columns can be used to make the allele count table.
For example, `107:97,93:103` can be visualize like:

| Group      | Allele 1 | Allele 2 |
|------------|----------|----------|
| **Group0** | 107      | 93       |
| **Group1** | 97       | 103      |

If you want a more visual representation, you can use the `--gaf` option. 
This will generate a GAF file in the output directory, which can be used with the [sequenceTubeMap](https://github.com/vgteam/sequenceTubeMap) to visualize the associated path in the pangenome.

<p align="center">
<img src="pictures/seqTube.png" width="300">
</p>

Legend: Colors represent the different paths group (red: group 1 & blue: group 0) and opacity represente the number of samples in that paths (number of samples passing trought each paths % 60).

#### Quantitative phenotypes

To extract the information about which sample carries each allele, we will implement a function in the companion R package.
It will find the snarl of interest in the intermediate file containing the genotypes, then combine it with the phenotype and prepare figures. 

### Manhattan and QQ Plots

The companion R package can also generate Manhattan plots and QQ plots.
