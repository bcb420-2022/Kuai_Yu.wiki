# Objectives:
- Perform Data set Pathway and Network Analysis

## Time

- expected: 8hr
- actual: 8hr

# Procedures
## Non-thresholded Gene set Enrichment Analysis
### Prepare .rnk file
* To prepare rank file, I first load data from assignment 2. Then I compute rank from log P value and sign of log fold change.
* Then I output the rank file using `write.table`. However, when I upload rnk file to GSEA, it shows error "Data was missing in all rows!".
Then I check with rnk file standard, realizing that, in rank field, each field is separated with tab. Thus, we need to put `sep = "\t"` in the `write.table`'s argument.


### Run GSEA
I use GSEA(version 4.2.3) for Non-thresholded Gene set Enrichment Analysis with the following
parameters

* Number of permutation: 1000
* Max size: 500
* Min size: 15

Geneset: I use Reactome downloaded from gprofiler. 

## Visualize your Gene set Enrichment Analysis in Cytoscape
Use result from GSEA to run enrichment map
For ESR1 vs CTL, there are 50 nodes and 406 edges, for RECQ1 vs CTL, there are 273 nodes and 6469 edges
They are both run with p-value cutoff of 0.05 and combined 50% similarity coefficient with a cutoff of 0.375.


## Add a post analysis to your main network using specific transcription factors, microRNAs or drugs

I use drugbank dataset from BaderLab to run the post analysis.
In the research by Jae Heon Jeong et al., palbociclib, alpelisib, ribociclib, dexamethasone, checkpoint kinase inhibitor AXD 7762, irinotecan, milademetan tosylate, R05045337, cisplatin, prexasertib, and olaparib are promising
drug candidates for ESR1.

# Result
The enrichment result support conclusion discussed in the original paper. The
original paper discuss that both ESR1 and RECQ1 knockdown lead to deregulation
of estrogen pathways. The same is  observed in both this enrichment result and 
A2.

The srebf and srebp cholesterol are downregulated, while there are evidence showing that variation of ESR1 influence HDL-cholesterol.
Also, we found RECQ1 knockdown leads to upregulation of repair synthesis, and there are also evidence that
showing the RECQ1 is deeply involved in DNA repair

# Conclusion
A3 is finished
# Reference
Fabregat, Antonio, Steven Jupe, Lisa Matthews, Konstantinos Sidiropoulos, Marc Gillespie, Phani Garapati, Robin Haw, et al. 2018. “The Reactome Pathway Knowledgebase.” Nucleic Acids Research 46 (D1): D649–55.

Jeong, Jae Heon, Jae Won Yun, Ha Young Kim, Chan Yeong Heo, and Sejoon Lee. 2021. “Elucidation of Novel Therapeutic Targets for Breast Cancer with Esr1-Ccdc170 Fusion.” Journal of Clinical Medicine 10 (4): 582.

Klos, Kathy LE, Eric Boerwinkle, Robert E Ferrell, Stephen T Turner, and Alanna C Morrison. 2008. “Esr1 Polymorphism Is Associated with Plasma Lipid and Apolipoprotein Levels in Caucasians of the Rochester Family Heart Study* s⃞.” Journal of Lipid Research 49 (8): 1701–6.
Kucera, Mike, Ruth Isserlin, Arkady Arkhangorodsky, and Gary D Bader. 2016. “AutoAnnotate: A Cytoscape App for Summarizing Networks with Semantic Annotations.” F1000Research 5.

Lu, Xing, Christophe E Redon, Wei Tang, Swetha Parvathaneni, Bayan Bokhari, Subrata Debnath, Xiao Ling Li, et al. 2021. “Genome-Wide Analysis Unveils DNA Helicase Recq1 as a Regulator of Estrogen Response Pathway in Breast Cancer Cells.” Molecular and Cellular Biology 41 (4): e00515–20.

Reimand, Jüri, Tambet Arak, Priit Adler, Liis Kolberg, Sulev Reisberg, Hedi Peterson, and Jaak Vilo. 2016. “G: Profiler—a Web Server for Functional Interpretation of Gene Lists (2016 Update).” Nucleic Acids Research 44 (W1): W83–89.

Wishart, David S, Yannick D Feunang, An C Guo, Elvis J Lo, Ana Marcu, Jason R Grant, Tanvir Sajed, et al. 2018. “DrugBank 5.0: A Major Update to the DrugBank Database for 2018.” Nucleic Acids Research 46 (D1): D1074–82.
