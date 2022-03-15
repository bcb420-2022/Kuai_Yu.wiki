# Objectives:

- Perform Differential gene expression on my data
- Perform over-representation analysis on my data

## Time

- expected: 8hr
- actual: 

# Procedures
## Differential Gene Expression
### Calculate p-values for each of the genes in your expression set. How many genes were significantly differentially expressed? What thresholds did you use and why?
I perform two differential gene expression analysis.
* I use Quasi liklihood model for differential expression analysis since it is recommended for bulk rna-seq data

The first one is recq1 knockdown vs control
* There are 553 genes are significantly expressed


The second one is esr1 knockdown vs control
* There are 2284 genes are significantly expressed

### Multiple hypothesis testing 

Then I use Benjamini & Hochberg (fdr) for multiple hypothesis testing in `topTags`.

Also, I use 0.05 as the threshold. This is because pvalue < 0.05 
is statistically significant and it is a commonly used statistic threshold.

As a result, 46 genes passed in recq1 knockdown vs control,

1160 genes passed in esr1 knockdown vs control

###  Show the amount of differentially expressed genes using an Volano Plot 
Then I display the them in Volano Plot 

### Visualize your top hits using a heatmap. Do you conditions cluster together? Explain why or why not.

## Thresholded over-representation analysis
### 1. Which method did you choose and why?

Use g:profiler since it performs functional enrichment analysis.

### 2. What annotation data did you use and why?

Use Reactome, WikiPathways
### 3. How many genesets were returned with what thresholds?
### 4. Run the analysis using the up-regulated set of genes, and the down-regulated set of genes separately. How do these results compare to using the whole list (i.e all differentially expressed genes together vs. the up-regulated and down regulated differentially expressed genes separately)?

- Present your results with the use of tables and screenshots. All figures should have appropriate figure legends.

- If using figures create a figures directory in your repo and make sure all references to the figures are relative in your Rmarkdown notebook.

# Result

# Conclusion


# Reference