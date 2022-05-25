### Bait files
Examples:

```
PGSC0003DMP400054926;Solyc02g014730;Solyc04g011600;AT5G41040;AT5G23190;AT3G11430
```

```
PGSC0003DMP400054926
Solyc02g014730
Solyc04g011600
AT5G41040
AT5G23190
AT3G11430
```

or even (you probably shouldn't rely on this too much):

```
PGSC0003DMP400054926
PGSC0003DMP400018704
Solyc03g097500
Solyc02g014730, Solyc04g011600			AT5G41040 AT5G23190	AT3G11430
```

### Expression matrix file
A matrix file is a CSV file that starts with a header line of column names. The
first column are the gene names; its column name is ignored and may be empty.
The other columns are the expression values. Each column represents a
condition/experiment. So, each row is a gene and its expression levels under
various conditions.

The separator and whether values are quoted is autodetected (best-effort). Line
endings and encoding are also autodetected. Tabs are a popular separator (TSV
file), but it risks hard to spot problems such as accidentally mixing tabs and
spaces, accidentally including a double tab in some places or adding trailing
tabs/whitespace. If you have trouble with your TSV file, try using `,` as
separator instead (i.e. a CSV file) and check for the above problems.

For example:

```
gene,Heinz_bud,Heinz_flower,Heinz_leaf
Solyc02g085950,12710.51,10259.24,122316.7
Solyc10g075130,22209.16,46884,.78
Solyc04g071610,4880.03,2966.38,310.43
```

In the example, Solyc04g071610 has an expression level of 310.43 in the leaf.

### Gene families file
A YAML file which maps family names to the gene names it contains. The
easiest and most robust way of generating YAML is to use a [YAML library][YAML]
(see Projects) for your favourite programming language.

Gene names should match the names used in your expression matrices. Genes
should not appear in multiple families, however it is fine if a gene does not
appear in any family.

Examples:

```
'family1': ['gene1', 'gene2']
'family2': ['gene3', 'gene4', 'gene5']
```

```
family1:
  - gene1
  - gene2

family2:
  - gene3
  - gene4
  - gene5
```


[YAML]: https://yaml.org/