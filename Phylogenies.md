
## Phylogenetic trees

We used GLUE to implement an automated process for deriving midpoint rooted, annotated trees from the alignments included in our project.

Trees were constructed at distinct taxonomic levels:

1. **[Genus-level](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/tree/master/trees/main-root)**
2. **[Species-level](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/tree/master/trees/main-species)**

Species level trees were reconstructed from a filtered set representing **all available GenBank sequences** for that species, and for distinct genes and ORFs in the deltaretrovirus genome. Taxa sets were filtered based on alignment coverage (minimum 50% coverage for the gene feature under examination).

All trees are associated with **annotation files**, so that sequence-related information can be displayed on tree tips. We recommend using **[FigTree](https://github.com/rambaut/figtree)** to view these trees.

Note: some deltaretrovirus species have an insufficient number of published sequences for phylogeny reconstruction, once filters have been applied.

*****