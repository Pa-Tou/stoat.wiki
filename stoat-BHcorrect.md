`stoat BHcorrect` is used to perform the Benjamini-Hochberg procedure and add the adjusted p-value to a tsv file produced by [`stoat vcf`](https://github.com/Pa-Tou/stoat/wiki/stoat-vcf) or [`stoat graph`](https://github.com/Pa-Tou/stoat/wiki/stoat-graph). 

## Usage
```
stoat BHcorrect --tsv [tsv file] --p-index [index of p-value column (1-indexed)] --adjusted-p-index [index of adjusted p-value column]
```