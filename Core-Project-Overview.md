### **Comparative genomic analysis of deltaretroviruses using Deltaretrovirus-GLUE**

*****

**Deltaretrovirus-GLUE** provides a powerful framework for supporting *standardised* comparative analysis of deltaretrovirus genomes.

We have incorporated all published deltaretrovirus sequence data into this resource, along with curated 'side-data' (e.g. country of origin, host species), genome feature annotations, multiple sequence alignments, and phylogenies.

**Please note**: links to files on GitHub are mainly designed to indicate where these files are located within the repository. To investigate files (e.g. tree files) in the appropriate software context we recommend **[downloading the entire repository](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/zipball/master)** and browsing locally.

![Deltaretrovirus host species](../assets/images/deltaretrovirus-header2.jpg)

> Some of the mammalian species known to harbour deltaretrovirus infections. Left to right:  
> (i) [guenons](https://www.neprimateconservancy.org/guenons.html);  
> (ii) [geladas](https://www.neprimateconservancy.org/gelada.html);  
> (iii) [orang utan](https://doi.org/10.1111/j.1349-7006.1997.tb00293.x);  
> (iv) [cattle](https://www.sciencedirect.com/topics/veterinary-science-and-veterinary-medicine/bovine-leukemia-virus).

*****

### **Project-specific schema extensions**

*****

Deltaretrovirus-GLUE extends GLUE's **[core schema](http://glue-tools.cvr.gla.ac.uk/#/coreSchema)** through the incorporation of a number of additional fields in the sequence table, and a project-specific custom table: 'isolate'. These schema extensions are defined **[here](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/blob/master/glue/build/core/deltaSchemaExtensions.glue)**. The isolate table is linked to the main 'sequence' table via the sequence ID field. It contains information pertaining to viral isolates, e.g. species sampled, date and location of sample.

*****

### **Deltaretrovirus reference sequences**

*****

Deltaretrovirus-GLUE contains GLUE **[reference sequences](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/blob/master/glue/build/core/deltaMasterReferences.glue)** for all known deltaretrovirus species. Reference sequences are linked to auxiliary data in **[tabular format](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/blob/master/tabular/core/deltaretrovirus-reference-data.tsv)**.

For each deltaretrovirus species, we have created a 'master' reference sequence, as follows:

- **Primate T-lymphotrophic virus type 1**: (**[J02029](https://www.ncbi.nlm.nih.gov/nuccore/J02029)**)
- **Primate T-lymphotrophic virus type 2**: (**[M10060](https://www.ncbi.nlm.nih.gov/nuccore/M10060)**)
- **Primate T-lymphotrophic virus type 3**: (**[DQ093792](https://www.ncbi.nlm.nih.gov/nuccore/DQ093792)**)
- **Primate T-lymphotrophic virus type 4**: (**[EF488483](https://www.ncbi.nlm.nih.gov/nuccore/EF488483)**)
- **Bovine leukemia virus**: (**[K02120](https://www.ncbi.nlm.nih.gov/nuccore/K02120)**)

*****

### **Deltaretrovirus genome features**

*****

Deltaretroviruses have enveloped, spherical virions and a small, circular DNA genome ~3 kilobases (Kb) in length. The genome is characterised by a highly streamlined organization incorporating extensive gene overlap - the open reading frame (ORF) encoding the viral polymerase (P) protein occupies most of the genome and typically overlaps at least one of the ORFs encoding the core (C), and surface (S) proteins.

We defined a **[standard set of genome features](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/blob/master/glue/build/core/deltaFeatures.glue)** for deltaretroviruses and mapped the locations of these genome features onto our chosen reference sequences (**[see here](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/blob/master/glue/build/core/deltaMasterReferences.glue)**).

*****

### **Phylogenetic trees**

*****

We used GLUE to implement an automated process for deriving midpoint rooted, annotated trees from the alignments included in our project.

Trees were constructed at distinct taxonomic levels:

1. **[Genus-level](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/tree/master/trees/main-root)**
2. **[Species-level](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/tree/master/trees/main-species)**

Species level trees were reconstructed from a filtered set representing **all available GenBank sequences** for that species, and for distinct genes and ORFs in the deltaretrovirus genome. Taxa sets were filtered based on alignment coverage (minimum 50% coverage for the gene feature under examination).

All trees are associated with **annotation files**, so that sequence-related information can be displayed on tree tips. We recommend using **[FigTree](https://github.com/rambaut/figtree)** to view these trees.

Note: some deltaretrovirus species have an insufficient number of published sequences for phylogeny reconstruction, once filters have been applied.

*****

### **Related Publications**

*****

Singer JB, Thomson EC, McLauchlan J, Hughes J, and RJ Gifford  
**(2018)**  
GLUE: A flexible software system for virus sequence data.  
*BMC Bioinformatics* **[view](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2459-9)**

Zhu H, Dennis T, Hughes J, and RJ Gifford  
**(2018)**  
Database-integrated genome screening (DIGS): exploring genomes heuristically using sequence similarity search tools and a relational database.  
**[preprint](https://www.biorxiv.org/content/early/2018/04/25/246835)**  
