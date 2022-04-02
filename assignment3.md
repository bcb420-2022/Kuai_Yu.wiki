# Objectives:
- Perform Data set Pathway and Network Analysis

## Time

- expected: 8hr
- actual: 

# Procedures
## Non-thresholded Gene set Enrichment Analysis
### Prepare .rnk file
* To prepare rank file, I first load data from assignment 2. Then I compute rank from log P value and sign of log fold change.
* Then I output the rank file using `write.table`. However, when I upload rnk file to GSEA, it shows error "Data was missing in all rows!".
Then I check with rnk file standard, realizing that, in rank field, each field is separated with tab. Thus, we need to put `sep = "\t"` in the `write.table`'s argument.


### 


###  
### 
## Visualize your Gene set Enrichment Analysis in Cytoscape

## Interpretation and detailed view of results

# Result


# Conclusion

# Reference
