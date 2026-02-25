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

ddsHTSeq <-DESeqDataSetFromHTSeqCount(sampleTable=sampleTable,directory="counts/",
                                       design=~condition)
									   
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
```
rld<-rlog(dds, blind=FALSE)
plotPCA(rld,"condition")
```
