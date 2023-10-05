
This page describes several standard use cases. Note that all command lines should be run from the root of the github repository.

# Description of the example dataset

(I'll soon add another example to illustrate gene transfers)

## Primate dataset

Our example dataset consists of 8 gene families covering 13 primate species (extracted from the ENSEMBL database). I have sampled 1000 gene trees per gene family using MrBayes. The example data can be found under `data/primates/`. I also provide the reference rooted species tree.

# Gene tree reconciliation

In this example, I assume that the species tree is known, and that we only want to perform standard gene tree reconciliation. 

```
alerax -f data/primates/primate_families.txt -s data/primates/speciesTree.newick -o output_reconciliation --gene-tree-samples 100
```

You can see from the logs that the transfer rate is minimal (10^-7).
You can see an overview of the number of events happening at each branch of the species tree in `output_reconciliation/reconciliations/perspecies_eventcount.txt`. There were a few DL events but no HGT. In this example, there seems to be very little uncertainty because most of the 100 samples seem to recover the same events. 

The family `family_381` seems to have quite a lot of gene copies. If you open `output_reconciliation/reconciliations/perspecies_eventcount.txt`, you will get a summary of the per-species events (averaged over all 100 samples). There was 3 duplications at the root of the species tree (in my run, the label of the root was `Node_PanUUUTroglodytes_MicrocebusUUUMurinus_0`). You can visualize individual reconciled gene tree samples with [Thirdkind](https://github.com/simonpenel/thirdkind/wiki). For instance,if you use a local installation of thirdkind (you can also use the web interface):
```
thirdkind -f output_reconciliation/reconciliations/all/family_381_11.xml
```








# Species tree inference

# Statistical tests


# Estimating per-family DTL rates