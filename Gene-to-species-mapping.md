You need to specify the mappings from gene leaves to species leaves.
We currently support three formats (they are auto-detected at runtime).
If you want us to support more formats, please open an issue.
This page lists examples of the supported mapping file formats.

## Species-genes mapping file (PHYLDOG format)

Species tree: 

```
((species1, species2), species3);
```

Gene tree distribution:
```
((gene1, gene2), (gene3, gene4), (gene5, gene6));
((gene1, gene3), (gene2, gene4), (gene5, gene6));
((gene1, gene2), (gene3, gene5), (gene4, gene6));
```


PHYLDOG-format mapping file:
```
species1:gene1;gene2;gene3
species2:gene4;gene6
species3:gene5
```





## Genes-species mapping file (TreeRecs format)

Species tree:
```
((species1, species2), species3);
```

Gene tree distribution:
```
((gene1, gene2), (gene3, gene4), (gene5, gene6));
((gene1, gene3), (gene2, gene4), (gene5, gene6));
((gene1, gene2), (gene3, gene5), (gene4, gene6));
```

TreeRecs-format mapping file:
```
gene1 species1
gene2 species1
gene3 species1
gene4 species2
gene6 species2
gene5 species3
```

## Mapping inferred from the taxa names
**When no mapping file is given**, the mappings are inferred from the gene and species taxa names.
The species names should not contain underscores (`_`) and the gene taxa names should start with the species name followed by an underscore. The species taxa are read from the species tree file, and the gene taxa are read from the gene trees:

Species tree:
```
((species1, species2), species3);
```

Gene tree distribution (I only show the first tree):
```
(((species1_gene1, species1_gene2), species1_gene3), (species2_gene4, species3_gene5));
```

Note that you don't need to number the species and genes. The gene trees should have unique labels.
