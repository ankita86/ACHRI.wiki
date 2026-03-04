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


## Exploring dds object

```
dds
colnames(dds)
rownames(dds)
assay(dds)
colData(dds)
resultsNames(dds)

```

## Differential Gene Expression 

```
res<-results(dds,contrast=c("condition","D158","D17"))
summary(res)

```



## Filtering results - based on P-values and log fold changes 

```

resOrdered <- res[order(res$pvalue),]
resSig <- subset(resOrdered, padj < 0.05) 
## ignoring NA's while counting
sum(res$padj < 0.1, na.rm=TRUE)
resSig_up<-subset(resSig,log2FoldChange>1)
resSig_down<-subset(resSig,log2FoldChange<1

```
## results function contains a number of arguments to customize the results table

```
# adjusted p-value <0.05
res05 <- results(dds, alpha=0.05)
```

## Histogram of P-values 
```
hist(res$pvalue)

## switch to the concept of multiple testing correction and try to relate to P-values distribution tutorial
```



## Visualization

plotMA(resLFC, ylim=c(-2,2))