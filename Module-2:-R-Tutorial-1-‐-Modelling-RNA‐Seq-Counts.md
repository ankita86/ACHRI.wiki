
### Relation between mean and variance: 

_**Set your directory path to the folder : RNASeqWorkshop2026_Bundle**_

_**Your directory should have: counts folder as well as samples.csv files for further analysis**_



```
### Expression of Gene x and Gene y across three replicates -

x <- c(100,102,98)
y <- c(20,100,180)
													
mean(x); var(x)
mean(y); var(y)
```

Mean = average value

Mean tells you how much expression on average

Variance measures spread. It answers:

How far are the values from the mean?

If numbers are tightly clustered → small variance

If numbers are far apart → large variance

**Mean tells you where the center is.**

**Variance tells you how spread out the data are around that center.**



* # WHICH MODEL IS A GOOD APPROXIMATION FOR YOUR RNA-SEQ DATASET? 

### First analyze the distribution of RNA-Seq Counts - 

```

# Read count files of all three replicates of one sample group (2 columns: Gene  Count)
df1 <- read.table("counts/SRR15338530.input", 
                 header = FALSE, 
                 sep = "\t", 


df2 <- read.table("counts/SRR15338531.input", header=FALSE, sep="\t",
                  col.names=c("Gene","Count2"))
df3 <- read.table("counts/SRR15338532.input", header=FALSE, sep="\t",
                  col.names=c("Gene","Count3"))


# ## use base R to merge files , Merge by gene
df_temp <- merge(df1, df2, by="Gene")
df <- merge(df_temp, df3, by="Gene")

```               col.names = c("Gene", "Count1"))




```
# Recommended (log scale)
# Without log:High-expression genes dominate plots, Low-expression genes get squished near zero. You can’t visually interpret structure
# With log: Differences become proportional, Low counts become visible, Scale becomes interpretable.

hist(log10(df$Count + 1),
     breaks = 50,
     main = "Histogram of log10(Count + 1)",
     xlab = "log10(Count + 1)")
```


### EXPLORE THE RELATIONSHIP BETWEEN MEAN AND VARIANCE ACROSS THREE REPLICATES - 


```
# calculate mean and variance across replicates - use counts column
df$mean <- rowMeans(df[,2:4])
df$variance <- apply(df[,2:4], 1, var)


plot(log10(df$mean + 1),
     log10(df$variance + 1),
     pch=16, cex=0.5,
     xlab="log10(Mean + 1)",
     ylab="log10(Variance + 1)",
     main="Mean–Variance Relationship (log scale)")

abline(a = 0, b = 1, col = "red", lwd = 2)


```
