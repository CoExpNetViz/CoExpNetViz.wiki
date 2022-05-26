You can create a co-expression network by filling in a dialog or by executing a
command in [scripts or the Cytoscape command line][cytoscape automation]. The
latter is convenient to avoid retyping inputs. For help about the command,
execute `help coexpnetviz` and `help coexpnetviz create_network`. Remember to
quote command arguments containing `,` or `;` with `"`, for example:

```
coexpnetviz create_network baitsSource=File baitsFile=/home/user/example/baits_two_species.txt expressionMatrices="/home/user/example/arabidopsis_dataset.txt;/home/user/coexpnetviz/example/tomato_dataset.txt" networkName=my_network geneFamiliesFile=/home/user/example/plaza_mono_and_dicot_v3_fams.yml
```

TODO gene fams won't be part of the example tgz but instead the tutorial will
show how to download plaza gene fams and convert them to the desired format.
For now please ignore the gene families arg to follow the tutorial.

Files for the above command can be found in
[example.zip](https://github.com/CoExpNetViz/coexpnetviz-data/blob/main/example.zip). If your current Cytoscape session has
never been saved before, you'll also need to provide an `outputDir` in the above
command as it defaults to a subdirectory of your session location. The output
directory stores coexpnetviz.log and intermediate results.

The tutorial will continue with the dialog instead. To open the dialog, select
`Apps > Create co-expression network` from the Cytoscape menu. You can hover
over each input field for a tooltip. CoExpNetViz needs a subset of genes to use
as baits, other genes will be compared against the baits to check for
co-expression. Please fill in the following:

- Network name: `my_network`
- Baits source: `File`
- Baits file: `/home/user/example/baits_one_species.txt`
- Expression matrix 1: /home/user/example/arabidopsis_dataset.txt
- Expression matrix 2: /home/user/coexpnetviz/example/tomato_dataset.txt
- Note: The order in which you provide matrices does not matter, all matrix dialog fields are unioned. The first 5 fields are provided as a more convenient alternative to the 'Expression matrices' field as you can browse for the file, while the latter is offered in case you need more than 5 matrices.
- Gene families file: `/home/user/example/plaza_mono_and_dicot_v3_fams.yml`

The percentiles can be tweaked to move the cutoff points for genes to be
considered co-expressed. E.g. increasing the upper percentile from 95 to 97
will increase the minimum correlation for us to consider 2 genes co-expressed;
i.e. you will see less green edges (edges will be explained below). Lower the
upper percentile and you'll get more green edges. The lower percentile will
affect anti-correlated / red edges, e.g. lowering it from 5 to 3 will reduce
the amount of red edges.

Submit the dialog. CoExpNetViz will install its backend with conda for you (and
keeps it up to date) and creates the network.


### Output
The created network has 3 types of nodes:

- bait: represents a single bait gene. They are white and diamond shaped.
- family: represents the genes of a family which (anti-)correlate with a bait.
- gene: represents a gene which is neither a bait, nor appears in a family, but
  does (anti-)correlate with a bait.

Genes which do not (anti-)correlate with any bait are not represented by any
node. All other genes are represented by exactly one node in the network.

Nodes are partitioned into partitions, denoted by their color by the baits they
(anti-)correlate to. Bait nodes are the white partition. The CoExpNetViz layout
groups nodes by their partition. Partitions containing just a single node are
grouped together (but each node will have a different colour and partition id).
You can always restore this layout (in case you tried a different one) by
selecting `Layout > CoExpNetViz` in the Cytoscape menu.

Nodes have the following attributes:

- id: Unique node id.
- label: Labels are unique (but often don't make valid identifiers, e.g. they
  may contain spaces).
- colour: Node display colour.
- type: `bait`, `family` or `gene`.
- family: The family the genes represented by this node are part of, if any.
- genes: Genes represented by the node. For family nodes these are all genes of
  the family which sufficiently (anti-)correlate with a bait.
- partition_id: Id of the partition the node is part of. Bait nodes form a
  partition. Other nodes are partitioned by the subset of baits they correlate
  with. I.e. nodes of the same partition correlate to the same baits.

Edges between a bait node and another node denotes the bait is sufficiently
(anti-)correlated to the gene expression of the gene(s) represented by the
other node. A green edge denotes correlation, a red edge denotes
anti-correlation. The darker the color, the stronger the correlation. Edges
have a `max_correlation` attribute, which is the strongest Pearson correlation
of the bait and each gene represented by the non-bait node (i.e. excluding
correlation values that were cut off by the tresholds).

Dotted edges between baits denote homology, i.e. they are of the same family.

There are no self (`x-x`), synonymous (`x-y` and `y-x`) or duplicate
(`x-y` and `x-y`) edges.

The following files are saved in a directory `{network_name}_{datetime}` next
to your Cytoscape session file (the `.cys` file):

- `{expression_matrix}.correlation_matrix.txt`: Correlations between genes and
  baits of the expression matrix before any cutoffs have been applied.
- `{expression_matrix}.sample_matrix.txt`: Correlations between a sample of
  genes of the expression matrix. This sample is used to derive the matrix'
  percentiles.
- `{expression_matrix}.sample_histogram.png`: Frequency of sample matrix
  values. The red vertical lines are the percentiles. Correlations ranging
  between the red lines are cut off.
- `{expression_matrix}.sample_cdf.png`: Cumulative distribution function
  (discrete) of the sample matrix values. The red horizontal lines are the
  percentiles used, divided by 100. The points where the red lines first
  intersect with the function, roughly (depending on how jumpy the function is
  in that part) mark the cutoff thresholds (imagine a vertical line at the
  intersection and read the correlation value on the X-axis).
- `percentile_values.txt`: Lower and upper percentile cutoffs used for each
  expression matrix.
- `significant_correlations.txt`: Correlations between genes and baits after
  cutoffs have been applied.
- `coexpnetviz.log`: Further details of the run: coexpnetviz version, warnings, ...


[Cytoscape automation]: https://manual.cytoscape.org/en/stable/Command_Tool.html