## See full report[[here]](https://github.com/bcb420-2022/Karen_Kuang/blob/main/A2_Yinni_Kuang.html)
- Downloaded is required to view the html file, github only links to raw file. 

## Objectives (Project Outline)
1. Using the normalized expression data created in Assignment #1, rank these genes according to differential expression. 
> * Define model design to be used for calculating differential expression. (revisit MDS plot from Assignment #1 to demonstrate your choice of factors in the model)
> * Calculate p-values for each gene in the expression set. (#genes significantly differentially expressed; explain thresholds of choice)
> * Use **multiple hypothesis testing** to correct p-values. (#genes that passed correction; explain the method used) 
> * Show the amount of differentially expressed genes using an **MA Plot or a Volcano plot**. **Highlight genes of interest**.
> * Visualize top hits using a **heatmap**. Explain condition clustering if clustering exists. 

2. Once the ranked gene list (**significantly up-regulated and down-regulated**) is produced, perform thresholded enrichment analysis to highlight dominant themes in the top set of genes. 
> * Explain the choice of **enrichment method**.
> * Explain the choice of **annotation data** and its version.
> * Display # genesets returned and the thresholds used?
> * _**Run the analysis using the up-regulated set of genes, and the down-regulated set of genes separately**_. Compare results to using the whole list of all differentially expressed genes together.
> * Present your results with **tables and screenshot**s. Create a **figures directory** in your repo and make sure all references to the figures are relative in your Rmarkdown notebook.

3. Final interpretations
* Does this enrichment analysis support conclusions or mechanisms discussed in the original paper?
* Are there publications that support some of the results from this analysis? If so how.

### Duration 
Estimated time: 5 Days \
Actually spent: 5 Days\
Work documented on: March 7th, March 11th, March 14th

***

## Progress
1. ### Differential Expression (DE) Analysis in R
   * I started off by retrieving the normalized count data from the previous analysis in Assignment 1. Grouping the data by sex and age (the only two covariates used by authors of the study), I re-examined the separation of my data using two MDS plots. This confirmed the finding of A1 --- that this data contains no clear grouping by these general variables, more analysis is needed to visualize the clustering.
   * Moving on to model design for DE. I first fitted a **gene-wise negative binomial generalized linear model** to the data using modified code from the lecture. Then, in the spirit of testing out other models, I tried to design my own linear model for the data. The rationale for this attempt is to try to replicate what the authors did in their original publication. 
> GENERALIZED LINEAR MODEL:
1. Using **_glmQLFTest()_** function from the edgeR package, I calculated DE of the bulk RNA-seq data.
2. Then I applied the Benjamini Hochberg Multiple Testing Correction to the model output using function _**topTags()**_
3. FDR correct p-values were evaluated and the data is found to be an ok fit for this model after correction.
4. Using **log Fold Change (logFC)** as an identifier of over(+ logFC)/under(- logFC) gene expression, the up-regulated and down-regulated gene lists was generated under the p-value threshold of 0.01.
5. Volcano plot and heat map were plotted to visualize the output data.

> LINEAR MODEL:
1. I first set up the covariates using detailed age and sex specifiers. (as the authors mentioned in their paper)
2. Then, I fitted the linear model to the RNA-seq data using function **_lm()_** from the **stats** package.
3. Instead of logFC, I selected β-value to help differentiate between the up (β > 0) and down (β < 0) regulated genes in older compared to younger individuals. β here refers to the "power" of a test --- which is one minus the probability of type II error.
4. Unfortunately, no genes were outputted by this model past FDR correction. This seems to suggest that this purly linear model does NOT fit our data as well as the negative binomial generalized model.
5. Volcano plot and heat map were plotted to visualize the data.
   
2. ### Over-Representation Analysis (ORA) in g:Profiler web browser
   * A total of **899** genes was identified as significantly differentially expressed by the generalized linear model under p-value < 0.01. Out of which, **528 genes were up-regulated**; **321 genes were down-regulated** in older compared to younger individuals.
   * I copied the gene names into the search space in g:profiler's web browser and selected four annotation databases **KEGG, Reactome, WikiPathways, and GO:biological process** for cross-referencing.
   * Separated ORA was performed for up and down-regulated genes, a combined gene list was also used as input. 
   * Screenshots of the outputs were included in the R markdown report.
   * A table of notable pathways and key gene functions was also created to summarized result. 

**Completed task**

***

## Reflection & Outlook
#### Negative Binomial Generalized Linear Model
> Statistical models vary when it comes to DE for RNA sequencing (RNA-Seq) data. The general linear model is often a popular choice given a sampling distribution where the observed variance is greater than the assumed variance. (i.e. over-dispersion) There could be several sources that cause over-dispersion in RNA-Seq data, including the variability in biological replicates due to heterogeneity within a cell population; the possible correlation between gene expressions due to regulation; and other uncontrolled variations. Popular models to safeguard against over-dispersion include the negative binomial distribution, beta-binomial distribution, or two-stage Poisson distribution. (Fang et al, 2012)\

> For example, for genes with significant dispersion, **edgeR** applies the **_quasi-likelihood statistic_** (_defined as the ratio of the likelihood statistic and an estimate of over-dispersion_) to estimate the Negative Binomial parameters, and then uses the generalized linear model likelihood ratio test (edgR::glmQLFit()) to discover differentially expressed genes. This function is used in our analysis.\

> A normal linear model requires that the response variable follows the normal distribution whilst the generalized linear model is an extension of it that allows the specification of models whose response variable follows different distributions (e.g. negative binomial). The former has recently been advocated more reliably maintain control of type I error rates in tests for no association while losing little in power, whereas the latter allows for more flexibility in the input data. 

#### ORA Results
> Interestingly, the ORA output from the combined gene list reflected the respective result of up-regulated gene list more so than the down-regulated gene list. This is because the P-values of genes in the up-regulated gene lists were more significant than those in the down-regulated list. This same trend was brought up in the original publication.
> However, there wasn't a visible parallel between the functional annotations identified by my ORA compared to the original study. The study was focused on the skeletal muscle aging process, but in my results, genes/pathways associated with muscle and senescence were not so clearly highlighted. This may be due to the exclusion of noncoding RNAs, including pseudogene-encoded RNAs and antisense RNAs, as well as specific splice variants of skeletal muscle proteins that were excluded in my initial data cleaning/normalization process. These were all included in the original study, some of these genes turned out to be differentially altered with aging according to authors of the study.


## References & Useful Resources
* Fang, Z., Martin, J. & Wang, Z. Statistical methods for identifying differentially expressed genes in RNA-Seq experiments. Cell Biosci 2, 26 (2012). [[DOI]](https://doi.org/10.1186/2045-3701-2-26)
* Mubeen S, Hoyt CT, Gemünd A, Hofmann-Apitius M, Fröhlich H, Domingo-Fernández D. The impact of pathway database choice on statistical enrichment analysis and predictive modeling. Frontiers in Genetics. (2019) [[DOI]](https://doi.org/10.3389/fgene.2019.01203)
* Reimand, J., Isserlin, R., Voisin, V. et al. Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. Nat Protoc 14, 482–517 (2019). [[DOI]](https://doi.org/10.1038/s41596-018-0103-9)
* Geistlinger L, Csaba G, Santarelli M, et al. Toward a gold standard for benchmarking gene set enrichment analysis. Briefings in Bioinformatics. 2020;22(1):545-556. [[DOI]](https://doi.org/10.1093/bib/bbz158)