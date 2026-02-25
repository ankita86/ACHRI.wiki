
### Relation between mean and variance: 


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



* # WHICH MODEL IS A GOOD APPROXIMATION FOR YOUR DATASET? 

### First analyze the distribution of RNA-Seq Counts - 

```

# Read count file (2 columns: Gene  Count)
df <- read.table("SRR15338530.input", 
                 header = FALSE, 
                 sep = "\t", 
                 col.names = c("Gene", "Count"))

```


```
# Recommended (log scale)
# Without log:High-expression genes dominate plots, Low-expression genes get squished near zero. You can’t visually interpret structure
# With log: Differences become proportional, Low counts become visible, Scale becomes interpretable.

hist(log10(df$Count + 1),
     breaks = 50,
     main = "Histogram of log10(Count + 1)",
     xlab = "log10(Count + 1)")
```


### EXPLORE THE RELATIONSHIP BETWEEN MEAN AND VARIANCE ACROSS REPLICATES - 

```
## use base R to merge files - 

df2 <- read.table("SRR15338531.input", header=FALSE, sep="\t",
                  col.names=c("Gene","Count2"))
df3 <- read.table("SRR15338532.input", header=FALSE, sep="\t",
                  col.names=c("Gene","Count3"))



# Merge by gene
df_temp <- merge(df1, df2, by="Gene")
df <- merge(df_temp, df3, by="Gene")


# Log transform 
x <- log10(df$Count1 + 1)
y <- log10(df$Count2 + 1)

plot(x, y,
     pch=16, cex=0.4,
     xlab="SRR15338530 (log10 counts)",
     ylab="SRR15338531 (log10 counts)",
     main="Replicate Scatter Plot")

abline(0,1,col="red",lwd=2)

```
