 # Objective
* Complete homework about GSEA
## Duration
Estimate: 30 min

Actual: 30 min
# Procedures
1. Download and install GSEA 
2. Load Data using GSEA
3. Run the GSEAPreranked with designated parameters
4. Work through questions in the handout
# Results

### Explain the reasons for using each of the above parameters.
The max geneset size helps focus on genesets that are relevant to our study, while the min geneset size excludes gene sets that are too small which are not useful. The gene set permutation is set so it will randomly assign genes to genesets to recompute ES


### What is the top gene set returned for the Mesenchymal sub type? 

It is HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

pvalue: 0.000

ES: 0.86

NES: 2.56

FDR: 0.000

Number of genes: 145

Top gene: FBN1


### What is the top gene set returned for the Immunoreactive subtype? 

It is RK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE

pvalue: 0.000

ES: -0.86

NES: -2.95

FDR: 0.000

Number of genes: 79

Top gene: PROCR

# Conclusion
Homework is finished

Gain skills in using GSEA

# Reference
Subramanian, Tamayo, et al. (2005), PNAS 102, 15545-15550, http://www.broad.mit.edu/gsea/