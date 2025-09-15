### Graphs
Stoat accepts graphs that implement the `handlegraph` interface from [libhandlegraph](github.com/vgteam/libhandlegraph). Specifically, it can use `.hg` and `.pg` formats from [libbdsg](https://github.com/vgteam/libbdsg), and `.gbz` format from [gbwtgraph](github.com/jltsiren/gbwtgraph). `GBZ` format is generally more efficient when there are many haplotype paths in the graph.
Stoat does not accept graphs in `.gfa` format, but conversion between formats is possible using the [vg](https://github.com/vgteam/vg) format.

GFA to PG
```
vg convert -p -g {graph-base}.gfa > {graph-base}.pg
```

GFA to HG
```
vg convert -a -g {graph-base}.gfa > {graph-base}.hg
```

GFA to GBZ
```
vg gbwt --gbz-format -g {GRAPH_BASE}.gbz -G ${GRAPH_BASE}.gfa
```

HG/PG to GBZ
```
vg gbwt -x {graph-base}.[hg|pg] -E --gbz-format -g {graph-base}.gbz
```

### Snarl decomposition / distance index
Stoat depends on the snarl decomposition of the graph, which is stored as part of the [distance index](https://github.com/vgteam/vg/wiki/Snarls-and-chains). Distances are not required in the index, but including them can speed up `stoat graph` because it allows snarls to be filtered based on size.

Get the snarls without distances
```
vg index -j {graph-base}.nodist.dist --snarl-limit 0 {graph-base}.[pg|hg|gbz]
```

Get the snarls and distances
```
vg index -j {graph-base}.dist {graph-base}.[pg|hg|gbz]
```

The snarl decomposition can sometimes be confounded by complex graphs, resulting in non-intuitive snarls that don't resemble real variants. To force the the snarls to be more regular, we can provide hints to the indexer about where the snarl tree should be rooted.
```
vg index -j {graph-base}.dist $(python3 indexing_scripts/get_snarl_backbone_nodes.py {graph-base}.[pg|hg]) {graph-base}.[pg|hg|gbz]
```
