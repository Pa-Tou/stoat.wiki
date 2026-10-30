This page explains how to make a plot like this with Bandage (and something to add text).
<img width="1400" height="948" alt="rice_subgraph" src="https://github.com/user-attachments/assets/927e350d-85a4-4649-b40f-25e051eaf10b" />

It is generally helpful to first sort the `stoat.assoc.pvalues` file by p-value:
```
(head -n 1 stoat.assoc.pvalues.tsv && tail -n +2 stoat.assoc.pvalues.tsv | sort -g -k 7) | bgzip -@ 8 > stoat.assoc.pvalues.sorted.tsv.gz
```

From the `stoat.assoc` output from stoat, we can first merge nearby variants to see get the bounds of a peak.
The `merge_loci.py` script has options for specifying which variants to keep, but since we need to sort the whole file it's easier to just use `head` or `awk` before the `sort -k2`.

```
(zcat stoat.assoc.pvalues.tsv.gz | head -n 1 - && zcat stoat.assoc.pvalues.tsv.gz | tail -n+2 - | sort -k2 -g | sort -k1 -s) | python3 scripts/merge_loci.py -
```

From a set of reference coordinates, get the subgraph containing the range, using the snarl tree to find everything nested even if it is off-reference.
For example:
```
vg chunk -p Nipponbare#0#chr3:16668899-16733440 -t 12 -S rice_mc.pb -x rice_mc.hg | vg convert -t 12 -f - > subgraph.chr3.16668899.16733440.chunkbysnarl.gfa
```

Next, we want to color the snarls that stoat flagged. 
Get the boundary nodes from the `stoat.assoc` file (assuming it has already been sorted by p-value, or use something like `awk '$7<0.00003 {print}` to filter by p-value).
```
zcat stoat.assoc.pvalues.sorted.tsv.gz | head -n 50 | grep chr3 | awk '$2>16668898 {print}' | awk '$3<16733441 {print}' | cut -f 4,5 | sed 's/\t/\n/g' | sed 's/[<>]//g' | sort | uniq | sed 's/$/,/g'`
```

We might also want to color a separate range, such as a gene.
```
vg find -p Nipponbare#0#chr3:16671715-16672328 -x rice_mc.gbz | vg convert -f - | grep "^S" | cut -f 2 | sed 's/$/,/g'
```

Conversely, we may want to get the reference offset of a node:
```
vg find -n 14328 -x bovine_clr-pg.gbz | vg paths -L -x -
```



