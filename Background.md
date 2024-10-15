### **Background/Description**

*****

**Deltaretroviruses** ([genus *Deltaretrovirus*](https://viralzone.expasy.org/91)) are a highly unusual genus of retroviruses ([family *Retroviridae*](https://viralzone.expasy.org/71)) that have only been identified in a restricted subset of mammalian species. They include the primate T-cell lymphotropic viruses (**PTLVs**) that infect apes (including humans) and Old World monkeys, and bovine leukemia virus (**BLV**) which infects cattle.

Like all retroviruses, deltaretroviruses cause common, persistent infections. Infection is frequently asymptomatic, but can lead to inflammatory and malignant disease over the longer term.

![Deltaretrovirus host species](./website/assets/images/deltaretrovirus-header.jpg)

> **Deltaretroviruses and their hosts**. Left to right: (i) mandrills, (ii) colobus monkeys, and (iii) chimpanzees are among the many species of African primate infected with deltaretroviruses. Human populations are also infected, and have been for millennia – deltaretroviral proviruses have been recovered from mummified remains in the Andes (iv), showing that deltaretroviruses were present in human populations that reached South America.

*****

This is **Deltaretrovirus-GLUE**, a GLUE project supporting comparative genomic and evolutionary analysis of [deltaretroviruses](https://viralzone.expasy.org/91). It contains a richly annotated sequence dataset for these viruses, comprised of both **[viral sequences](./website/html/viruses.html)** and **[endogenous retroviruses (ERVs)](./website/html/paleoviruses.html)**.

**There are a wide variety of ways in which the Deltaretrovirus-GLUE resource can be used**:

- To perform comparative genomic studies across the family *Deltaretrovirus*, e.g. as part of an investigation of deltaretrovirus diversity.

- To facilitate in-depth comparative investigations of any virus species or group within the family *Deltaretrovirus*.

- As a source of systematically organised information about **[endogenous retroviruses (ERVs) derived from deltaretroviruses](./website/html/paleoviruses.html)**.

*****

### **What is a GLUE project?**

*****

[**GLUE**](http://glue-tools.cvr.gla.ac.uk/) is an open, integrated software toolkit that provides functionality for storage and interpretation of sequence data.

**GLUE** supports the development of **“projects”** containing the data items required for comparative genomic analysis (e.g. sequences, multiple sequence alignments, genome feature annotations, and other sequence-associated data).

Projects are loaded into the **GLUE "engine"**, creating a relational database that represents the semantic relationships between data items. This provides a robust foundation for the implementation of **systematic comparative analyses** and the development of **sequence-based resources**.

The core schema of this database can be extended to accommodate the idiosyncrasies of different projects, and GLUE provides a scripting layer (based on JavaScript) for developing custom analysis tools.

Hosting of GLUE projects in an online version control system (e.g. GitHub) provides a mechanism for their stable, collaborative development.

Some examples of **'sequence-based resources'** built for viruses using GLUE include:

- [**COV-GLUE**](http://cov-glue.cvr.gla.ac.uk/): A GLUE resource for tracking genetic variation in SARS-COV2. CoV-GLUE contains a database of amino acid replacements, insertions, and deletions which have been observed in GISAID CoV-19 sequences sampled from the pandemic.

- [**RABV-GLUE**](http://rabv-glue.cvr.gla.ac.uk/): Tailored toward epidemiological tracking of rabies virus (RABV). Includes a database of RABV sequences and metadata from NCBI, updated daily and arranged into major and minor clades, and an analysis tool providing genotyping, analysis, and visualization of submitted FASTA sequences.

- [**HCV-GLUE**](http://hcv-glue.cvr.gla.ac.uk/): This GLUE resource aims to support analysis of drug resistance and vaccine escape in hepatitis C virus (HCV). A database of HCV sequences and metadata from NCBI, updated daily and arranged into clades (genotypes, subtypes). As well as pre-built multiple-sequence alignments of NCBI sequences, it includes an analysis tool providing genotyping, drug resistance analysis, and visualization of submitted FASTA sequences.

*****

### **What does building the Deltaretrovirus-GLUE project offer?**

*****

Deltaretrovirus-GLUE offers a number of advantages for performing comparative sequence analysis of deltaretroviruses:

1. **Reproducibility**: Bioinformatics analyses are notoriously difficult to reproduce. The GLUE framework supports fully reproducible comparative genomics through the introduction of data standards and a relational database to capture the semantic links between data items.

2. **Reusable data objects and analysis logic**: Data preparation is often the most time-consuming part of comparative genomic analyses. The GLUE framework ensures that work spent preparing high-value data items such as multiple sequence alignments need only be performed once. Hosting of GLUE projects in an online version control system such as GitHub allows for collaborative management of important data items and community testing of hypotheses.

3. **Validation**: Building GLUE projects entails mapping the semantic links between data items (e.g. sequences, tabular data, multiple sequence alignments). This process provides cross-validation and ensures a high level of data integrity.

4. **Standardisation of the genomic co-ordinate space**: GLUE projects allow all sequences to utilize the coordinate space of a chosen reference sequence. Contingencies associated with insertions and deletions (indels) are handled systematically.

5. **Predefined, fully annotated reference sequences**: This project includes fully annotated reference sequences for major lineages within the *Deltaretrovirus* family.

6. **Alignment trees**: GLUE allows linking of alignments constructed at distinct taxonomic levels via an **alignment tree** data structure. In the alignment tree, each alignment is constrained to a standard reference sequence, linking all multiple sequence alignments via a standardized coordinate system.

*****

### **Installing Deltaretrovirus-GLUE**

*****

On computers with [GLUE installed](http://glue-tools.cvr.gla.ac.uk/#/installation), the **Deltaretrovirus-GLUE** project can be instantiated by navigating to the project folder, initiating GLUE, and issuing the following command in the GLUE shell:

```
Mode path: /
GLUE> run file buildDeltaretrovirusCoreProject.glue
```

This will build the Deltaretrovirus-GLUE core project by executing the commands in [this file](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/blob/master/buildDeltaretrovirusCoreProject.glue).

The *Deltaretrovirus* project can be further extended to incorporate ERV sequences by executing the commands in [this file](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/blob/master/buildDeltaretrovirusPaleoProject.glue), as follows:

```
Mode path: /
GLUE> run file buildDeltaretrovirusPaleoProject.glue
```

The *Deltaretrovirus* paleovirus extension incorporates a set of endogenous viral elements (ERVs) recovered from the genomes of metazoan species. Building the paleovirus extension allows automated alignment and phylogeny reconstruction for individual ERV lineages in the project, based on the classifications in [these files](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/blob/master/tabular/erv/). Individual ERV sequences have been classified into sets considered likely to have arisen from the same germline colonization event. Loci have been named using a systematic approach (see [here](./website/paleoviruses.html) for details).

*****