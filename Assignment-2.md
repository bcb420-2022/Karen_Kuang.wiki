## See full report here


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
Actually spent: 4.5 Days\
Work documented on: March 7th, March 11th

***

## Progress
1. ### Differential Expression Analysis in R
   * We started off with extracting the normalized count data from previous analysis
   
2. ### Over-Representation Analysis in g:Profiler web browser



**Completed task**

***

## Reflection & Outlook

## References & Useful Resources