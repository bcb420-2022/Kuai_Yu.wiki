# Objectives:

- Perform Differential gene expression on my data
- Perform over-representation analysis on my data

## Time

- expected: 8hr
- actual: 

# Procedures
### Get data from a1
### Calculate p-values for each of the genes in your expression set. How many genes were significantly differentially expressed? What thresholds did you use and why?
I perform two differential gene expression analysis.
* I use Quasi liklihood model for differential expression analysis since it is recommended for bulk rna-seq data

The first one is recq1 knockdown vs control
* There are 553 genes are significantly expressed


The second one is esr1 knockdown vs control
* There are 2284 genes are significantly expressed

### Multiple hypothesis testing - correct your p-values using a multiple hypothesis correction method. Which method did you use? And Why? How many genes passed correction?

Then I use Benjamini & Hochberg (fdr) for multiple hypothesis testing in `togTags`.

As a result, 46 genes passed in recq1 knockdown vs control,

1160 genes passed in esr1 knockdown vs control

###  Show the amount of differentially expressed genes using an MA Plot 
Then I display the them in MA Plot 

### Visualize your top hits using a heatmap. Do you conditions cluster together? Explain why or why not.

# Result

# Conclusion


# Reference