## Background:
> * **Pathway enrichment analysis** refers to the statistical method used to identify pathways enriched in a given gene list, relative to what's expected by chance.

> * **g:Profiler** is a suitable web-based tool for analyzing (not ranked) gene lists that are naturally produced by certain omics data. (e.g. all somatically mutated genes in a tumor identified by exome sequencing; all proteins that interact with a bait in a proteomics experiment) A partial (non-whole-genome) ranked gene list should also be analyzed using g:Profiler.
> * **The platform searches in gene set databases for pathways whose genes are significantly enriched (i.e., over-represented) in the fixed list of genes of interest, as compared to all genes in the genome. It uses Fisher's exact test to compute the P values of each enriched pathway and applies multiple testing correction to generated the adjusted P values.**

## Run g:Profiler enrichment analysis with a provided query list of 485 genes.
### 1. Top biological pathways returned in:
* GO Biological Process ---> **immune system process** (GO:0006955), defined as "any immune system process that functions in the calibrated response of an organism to a potential internal or invasive threat".
* Reactome ---> **Immune System** (REAC:R-HSA-168256), which is quite self-explanatory.
* Wiki pathways ---> **TYROBP causal network in microglia** (WP:WP3945), defined as the "direct and indirect causal inputs upstream and downstream of Tyrobp in microglial cells."

### 2. The total number of genes involved in each of the returned genesets:
* 2748 genes --- [GO:BP: **immune system process**]
* 2041 genes --- [REAC: **Immune System**]
* only 63 genes - [WP: **TYROBP causal network in microglia**]

### 3. The number of genes from our query that are also found in the above genesets:
* 287 genes [GO:BP: **immune system process**]
* 218 genes [REAC: **Immune System**]
* 28 genes -[WP: **TYROBP causal network in microglia**]

### 4. Query setting manipulation:
In this step, I changed the g:profiler settings, limiting the size of the returned genesets to 5 ~ 200 genes. This had clearly changed the resulting display, excluding genesets that are too small or too large. Updated top terms are: **antigen processing and presentation** (GO:BP, 43/127 genes found); **Immunoregulatory interaction between a Lymphoid and a non-Lymphoid cell** (REAC, 46/181 genes found). WP has retained its top term as all its identified pathways fall between the 5 ~ 200 size range. 

### 5. Which of the 4 ovarian cancer expression subtypes does this list represent:
* According to the _Cancer Genome Atlas Research Network_, subtypes of ovarian carcinomas are termed ‘immunoreactive’, ‘differentiated’, ‘proliferative’, and ‘mesenchymal’ on the basis of gene content in the clusters.
* T-cell chemokine ligands CXCL11 and CXCL10 and the receptor CXCR3 are all included in our gene lists, high expression of these genes characterizes the **immunoreactive subtype**.

### 6. Pathways and associated geneset terms of _TFEC_ (the top gene returned):
**TFEC (ensembl gene id:ENSG00000105967)** is found in a few biological pathways in the GO:BP data source. Associated terms include: "response to stimulus", "cytokine production", and "positive regulation of biological processes".

## References
* Reimand, J., Isserlin, R., Voisin, V. et al. Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. Nat Protoc 14, 482–517 (2019). [[DOI]](https://doi.org/10.1038/s41596-018-0103-9)
* The Cancer Genome Atlas Research Network. Integrated genomic analyses of ovarian carcinoma. Nature 474, 609–615 (2011).[[DOI]](https://doi.org/10.1038/nature10166)

