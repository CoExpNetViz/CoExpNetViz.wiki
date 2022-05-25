First, the algorithm obtains, for each gene expression matrix, all
co-expression values (i.e. correlations) between the baits (present in the
matrix) and other genes (of the matrix).

Next, for each gene expression matrix, a sample of rows is taken and
co-expression is measured between all genes in the sample. The lower and upper
percentile of the distribution of co-expression values are taken. Genes are
considered co-expressed if their co-expression value is either less (or equal)
to the lower percentile or greater (or equal) to the upper percentile of the
corresponding expression matrix.

Having obtained the co-expression values between all baits and other genes, the
nodes and edges of the resulting network are built. There are 3 types of nodes:
bait, gene and family nodes. Respectively they represent a bait gene, a
non-bait gene and a gene family. Each gene corresponds to exactly one node.
When gene families are provided, non-bait genes are grouped into family nodes
and non-bait genes not appearing in any family become gene nodes. Gene and
family nodes which aren't co-expressed (correlated or anti-correlated) with any
bait are dropped from the network.

Next, bait-bait and bait-gene correlation edges are added between bait/gene
nodes whose genes are co-expressed, as well as between bait and family nodes
where at least one of the family's genes is co-expressed with the corresponding
bait. There are no edges between gene nodes.

Then, gene and family nodes are grouped into partitions in such a way that all
nodes in a partition are co-expressed with the same set of baits.

Finally, nodes and edges are annotated with attributes such as which genes of a
family node are actually co-expressed.