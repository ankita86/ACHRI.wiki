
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