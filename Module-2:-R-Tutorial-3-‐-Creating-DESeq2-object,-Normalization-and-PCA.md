# DESeq2 analysis - 

[DESeq2 Tutorial](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)



### Inputs required : Counts directory and Metadata

```
library("DESeq2")

sampleTable <- read.csv("samples.csv")

treatments=c("D17", "D158")
```

**_The object class used by the DESeq2 package to store the read counts and the intermediate estimated quantities during statistical analysis is the DESeqDataSet, which will usually be represented in the code here as an object dds._**

_**A DESeqDataSet object must have an associated design formula. The design formula expresses the variables which will be used in modeling. The formula should be a tilde (~) followed by the variables with plus signs between them (it will be coerced into an formula if it is not already)**_


```
## there are many ways of creating dds object

ddsHTSeq <-DESeqDataSetFromHTSeqCount(sampleTable=sampleTable,directory="counts/",
                                       design=~condition)
#It redefines the condition column in your DESeq2 object as a factor and 
#explicitly sets the order of its levels using the vector treatments	
								   
colData(ddsHTSeq)$condition <- factor(colData(ddsHTSeq)$condition,levels=treatments)

dds <-DESeq(ddsHTSeq)

```

```

# filtering might need to change depending on sample number
#This keeps genes that have: At least 10 reads in at least 2 samples
#Condition-specific genes are preserved, Very low-count noisy genes are removed

keep <- rowSums(counts(dds) >=10) >= 3
dds <- dds[keep,]

```


### PCA

_"The transformations implemented in DESeq2, vst and rlog, compute a variance stabilizing transformation which is roughly similar to putting the data on the log2 scale, while also dealing with the sampling variability of low counts. It uses the design formula to calculate the within-group variability (if blind=FALSE) or the across-all-samples variability (if blind=TRUE). It does not use the design to remove variation in the data. It therefore does not remove variation that can be associated with batch or other covariates (nor does DESeq2 have a way to specify which covariates are nuisance and which are of interest)."_



```
#blind=FALSE: Uses the design formula; blind=TRUE:Treats all samples as if no groups exist
#"So setting blind to FALSE is still for the most part not using the information about which samples were in which experimental group in applying the transformation."

rld<-rlog(dds, blind=TRUE)
plotPCA(rld,"condition")
```

```
## if you have gene IDs instead of gene symbols, this for human gene IDs and symbols - 
# Map ENSEMBL → SYMBOL (gene-level)
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("org.Hs.eg.db")


library(org.Hs.eg.db)
library(AnnotationDbi)

rowData(dds)$symbol <- mapIds(
  org.Hs.eg.db,
  keys = rownames(dds),
  column = "SYMBOL",
  keytype = "ENSEMBL",
  multiVals = "first"
)
```


## Recommendation : Save this dds object in a file using saveRDS or as a R data to use for the Tutorial 4
```
#saveRDS(dds, file="dds_deseq2.RDS")

```