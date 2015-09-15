Find paths allows the user to find the shortest or all paths between all
selected contigs. Simply select the contigs you would like to find paths
between and then select “Find paths” from the “tools” menu. “Find paths”
will search through the contig adjacency graph until it finds another
selected contig or reaches the user defined node or base pair limit.

![](https://github.com/mjsull/Contiguity/blob/gh-pages/images/image12.png)

**Illumina assembly mapped to a reference genome.** There is a gap in
the assembly between contigs 45 and 217 (panel a) by selecting both
contigs and using the “Find paths” tool Contiguity is able to
reconstruct this region of the chromosome (panel b).

![](https://github.com/mjsull/Contiguity/blob/gh-pages/images/image13.png)

**Max bp –** Depth of search in base pairs

**Max node –** Depth of search in contigs

**Max paths –** If this value is reached Contiguity will lower the
amount of nodes being searched

**Only find shortest path –** Only report the shortest path (in base
pairs) found