# Objectives:

- Select dataset and do initial processing
- Read paper

## Time

- expected: 8hr
- actual: 9hr

# Procedures
## Download data
- Select initial dataset: [GSE152323](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE152323)
## Assess
- Observe data using boxplots and density plots
## Map
- Map ensembl ID to HUGO symbols
- 346 unmapped genes
> most of them are deprecated
> use their ensemble ID as symbols
## Normalize
- Use TMM for normalization
# Result
- 13526 out of 56632 are genes are saved
# Conclusion
- Finished data download, clean and normalization

# Reference
Li, X.L., Lu, X., Parvathaneni, S., Bilke, S., Zhang, H., Thangavel, S., Vindigni, A., Hara, T., Zhu, Y., Meltzer, P.S., Lal, A., Sharma, S., 2014. Identification of RECQ1-regulated transcriptome uncovers a role of RECQ1 in regulation of cancer cell migration and invasion. Cell Cycle 13, 2431–2445.. doi:10.4161/cc.29419

Steipe, B. (n.d.). GEO2R - “A B C”. from
https://bcb420-2022.github.io/Bioinfo_Basics/de-genes.html#geo2r.

Robinson MD, McCarthy DJ and Smyth GK , 2010. edgeR: a Bioconductor package for differential expression analysis of digital gene expression data.
  Bioinformatics 26, 139-140

Davis, S. and Meltzer, P. S, 2007, GEOquery: a bridge between the Gene Expression Omnibus (GEO) and BioConductor. Bioinformatics, 14, 1846-1847

Steffen Durinck, Paul T. Spellman, Ewan Birney and
  Wolfgang Huber. 2009 Mapping identifiers for the integration of genomic datasets with the R/Bioconductor package biomaRt. , Nature Protocols 4, 1184-1191.
