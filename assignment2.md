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

Use g:profiler since it performs functional enrichment analysis.

and Use Reactome, WikiPathways for annotation data
### 3. How many genesets were returned with what thresholds?
### 4. Run the analysis using the up-regulated set of genes, and the down-regulated set of genes separately. How do these results compare to using the whole list (i.e all differentially expressed genes together vs. the up-regulated and down regulated differentially expressed genes separately)?

# Result

# Conclusion
This over-representation results support the conclusion discussed in the original
paper. In the original paper, author states that RECQ1 regulates ERa signalling.
Here, in my analysis, ESR-mediated signaling is down-regulated when RECQ1 is 
knocked down. Since ESR1 encodes ERa, we have evidence to say RECQ1 regulates 
ERa signalling. What's more, author also points out that RECQ1 depletion 
causes downregulation of gene sets associated with estrogen
response. In my analysis, Extra-nuclear estrogen signaling and Mammary gland 
development pathway is down-regulated when RECQ1 is knocked down. This provides 
another supporting evidence for relation between RECQ1 and estrogen. Also, author
states that many genes downregulated in ESR1 knockdown are not downregulated in
RECQ1 knockdown since RECQ1 could regulate only parts of ERa targets. This is also
observed in my analysis. They share many of the pathways like Mammary gland 
development pathway, but ESR1 knockdown has far more downregulated genesets. 

# Reference
Benjamini, Yoav, and Yosef Hochberg. 1995. “Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.” Journal of the Royal Statistical Society: Series B (Methodological) 57 (1): 289–300.
Consortium, Gene Ontology. 2004. “The Gene Ontology (GO) Database and Informatics Resource.” Nucleic Acids Research 32 (suppl_1): D258–61.
Fabregat, Antonio, Steven Jupe, Lisa Matthews, Konstantinos Sidiropoulos, Marc Gillespie, Phani Garapati, Robin Haw, et al. 2018. “The Reactome Pathway Knowledgebase.” Nucleic Acids Research 46 (D1): D649–55.
Klos, Kathy LE, Eric Boerwinkle, Robert E Ferrell, Stephen T Turner, and Alanna C Morrison. 2008. “Esr1 Polymorphism Is Associated with Plasma Lipid and Apolipoprotein Levels in Caucasians of the Rochester Family Heart Study* s⃞.” Journal of Lipid Research 49 (8): 1701–6.
Lu, Xing, Christophe E Redon, Wei Tang, Swetha Parvathaneni, Bayan Bokhari, Subrata Debnath, Xiao Ling Li, et al. 2021. “Genome-Wide Analysis Unveils DNA Helicase Recq1 as a Regulator of Estrogen Response Pathway in Breast Cancer Cells.” Molecular and Cellular Biology 41 (4): e00515–20.
Martens, Marvin, Ammar Ammar, Anders Riutta, Andra Waagmeester, Denise N Slenter, Kristina Hanspers, Ryan A. Miller, et al. 2021. “WikiPathways: Connecting Communities.” Nucleic Acids Research 49 (D1): D613–21.
Reimand, Jüri, Tambet Arak, Priit Adler, Liis Kolberg, Sulev Reisberg, Hedi Peterson, and Jaak Vilo. 2016. “G: Profiler—a Web Server for Functional Interpretation of Gene Lists (2016 Update).” Nucleic Acids Research 44 (W1): W83–89.