Note that some links point to [GeneRax](https://github.com/BenoitMorel/GeneRax) wiki pages. This is because AleRax and GeneRax often use the same conventions.

# Command line interface

To parallelize computations, please call `AleRax` with `mpiexec`. (`mpiexec -np NUMBER_OF_CORES build/bin/alerax [arguments]).

General commands:

|    Command                |  Comment  |
|---------------------------|-----------|
| `-h`, `--help`  | Print the help message |
| `-f`, `--families <value>`     | Families file to describe per-family MSA, gene tree etc. (Uses the same [syntax](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#families-file) as GeneRax) |
| `-s`, `--species-tree {filepath, random, MiniNJ}`     | Starting species tree. If the species tree is given as a file path, the corresponding file should contain one rooted bifurcating tree in newick format. `random` and `MiniNJ` generate a starting tree for species tree inference. `random` generates a random rooted species tree. `MiniNJ`infers a starting species tree from the gene trees with our distance method MiniNJ (see SpeciesRax paper). ) |
| `-p`, `--prefix <value>`     | Output directory. This directory will be created. 
| `--seed <value>`  | Random seed. Default is 123. |


Reconciliation model:

|    Command                |  Comment  |
|---------------------------|-----------|
| `-r`, `--rec-model {UndatedDL, UndatedDTL}`     | The probabilistic model used to compute the reconciliation likelihood. UndatedDL accounts for duplication and losses. UndatedDTL also accounts for horizontal gene transfers. Default is UndatedDTL. |
| `--transfer-constraint {NONE, PARENTS, RELDATED}`  | Define horizontal gene transfer constraints for the receiving species. `NONE` allows transfers to any species. `PARENT` (default value) forbids transfers to parents species. `RELDATED` forbids transfers to the past and requires the species tree to be relatively dated (TODO document!)  |
| `--prune-species-tree` | Activate pruned species tree mode. Recommended for species tree inference in presence of missing data that is not due to gene losses. |
| `--no-tl` | Disable TL events (only relevant for the `UndatedDTL model`). Makes the computations ~4x faster. |
| `--gamma-categories <value>`  | Set the number of gamma categories for the DTL probabilities: each category will have a different multiplier for the DTL probabilities. Default is `1`. |
| `--gene-tree-rooting {UNIFORM, ROOTED}`  | If set to `UNIFORM` (default value): gene trees are considered as unrooted, even if the input gene trees are rooted. If set to `ROOTED` the input gene trees must be rooted and AleRax will not consider the alternative root positions.|
| `--fraction-missing-file <filepath>`  | File with per-species fraction of missing genes (TODO: document) |
| `--species-categories <filepath>`  | File that defines species subtrees that share the same model parameters. (TODO: document) |

