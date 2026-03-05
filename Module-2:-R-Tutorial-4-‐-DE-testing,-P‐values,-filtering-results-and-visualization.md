### NOTE: Continue this tutorial using reading the saved dds object or create dds object by following the previous tutorial - 

[Module 2: Tutorial 3](https://github.com/ankita86/ACHRI/wiki/Module-2:-R-Tutorial-3-%E2%80%90-Creating-DESeq2-object,-Normalization-and-PCA)

## Exploring dds object

```
library(DESeq2)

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
summary(res$log2FoldChange)

#sum(resLFC$padj < 0.01 & abs(resLFC$log2FoldChange) > 2.5, na.rm=TRUE)
```



## Filtering results - based on P-values and log fold changes 

```

resOrdered <- res[order(res$pvalue),]
resSig <- subset(resOrdered, padj < 0.05) 
## ignoring NA's while counting
sum(res$padj < 0.1, na.rm=TRUE)
resSig_up<-subset(resSig,log2FoldChange>1)
resSig_down<-subset(resSig,log2FoldChange<1)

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


```
library("ggplot2")

```

### plot gene counts

```

#selecting gene by significance
plotCounts(dds, gene=which.min(res$padj), intgroup="condition", 
                 returnData=TRUE)
# by gene name
plotCounts(dds, gene="C4B_1", intgroup="condition", 
                 returnData=TRUE)
```

```
#Using ggplot

 e <- plotCounts(dds, gene="C4B_1", intgroup="condition", 
                 returnData=TRUE)
ggplot(e, aes(x=condition, y=count)) + 
  geom_point(position=position_jitter(w=0.1,h=0)) + 
  scale_y_log10(breaks=c(25,100,400))

```

### Log fold change shrinkage for visualization

```
## get rid of fold changes of genes with low counts , it is advisable to use lfcShrink both for visualization and ranking 
resLFC <- lfcShrink(dds, coef="condition_D158_vs_D17", type="apeglm")

```


### MA plot

**MA plot - "In DESeq2, the function plotMA shows the log2 fold changes attributable to a given variable over the mean of normalized counts for all the samples in the DESeqDataSet. Points will be colored blue if the adjusted p value is less than 0.1. Points which fall out of the window are plotted as open triangles pointing either up or down."**

```
plotMA(res, ylim=c(-2,2))
#Vs
plotMA(resLFC, ylim=c(-2,2))

```


### Volcano plot


```
library(EnhancedVolcano)
	
#For the most basic volcano plot, only a single data-frame, data-matrix, or tibble of test results is required, containing point labels, log2FC, and adjusted or unadjusted P values. The default cut-off for log2FC is >|2|; the default cut-off for P value is 10e-6.

EnhancedVolcano(resLFC,
    lab = rownames(resLFC),
    x = 'log2FoldChange',
    y = 'padj', # <-- use adjusted p-value, change this attribute if you want to use p-value
    pCutoff = 0.01, # FDR cutoff
    FCcutoff = 2.5,
    #xlim = c(-6, 6),
    #ylim = c(0, 100),
    pointSize = 1.5,
    labSize = 3
)

## note: this plot is very wide because of the nature of the dataset used - large fold change values spanning x-axis and significance on y-axis. 

```