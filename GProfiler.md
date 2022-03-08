# Objective
* Complet homework about G:Profiler
## Duration
Estimate: 30 min
Actual: 40 min
# Procedures
1. Work through questions in the handout
# Results
### What is the top term returned in each data source?
The top terms are:

Immune system process GO:0002376 in GO:Biological process

Immunes system REAC:R-HSA-168256 in Reactome

TYROBP causal network in microglia WP:WP3945 in WikiPathways



### How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

Immune system process GO:0002376: 2748

Immunes system REAC:R-HSA-168256 in Reactome: 2041

TYROBP causal network in microglia WP:WP3945 in WikiPathways: 63


### How many genes from our query are found in the above genesets?

Immune system process GO:0002376: 287

Immunes system REAC:R-HSA-168256 in Reactome: 218

TYROBP causal network in microglia WP:WP3945 in WikiPathways: 27

### Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes. 

The top terms are now:

antigen processing and presentation GO:0019882 in GO:Biological Pathways

Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell REAC:R-HSA-19 in Reactome

63286277806TYROBP causal network in microglia WP:WP3945 in WikiPathways
### Which of the 4 ovarian cancer expression subtypes do you think this list represents?

I think it is the chemokine expression in the immunoreactive subtype due to immunes stands out in the enrichment analysis
### Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?
Yes. There are 
1. response to stimulus GO:0050896
2. response to stressGO:0006950
3. cellular response to stimulus GO:0051716
4. positive regulation of biological process GO:0048518

# Conclusion
Homework is finished

Gain skills in reading results from g:Profiler

# Reference
Chen, G.M., Kannan, L., Geistlinger, L., Kofia, V., Safikhani, Z., Gendoo, D.M.A., Parmigiani, G., Birrer, M., Haibe-Kains, B., Waldron, L., 2018. Consensus on Molecular Subtypes of High-Grade Serous Ovarian Carcinoma. Clinical Cancer Research 24, 5037–5047.. doi:10.1158/1078-0432.ccr-18-0784

