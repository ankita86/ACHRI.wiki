Continue the data frame from tutorial 1 of Module 2 -

# SCATTER PLOT - 

```
# Log transform (IMPORTANT)
x <- log10(df$Count1 + 1)
y <- log10(df$Count2 + 1)

plot(x, y,
     pch=16, cex=0.4,
     xlab="SRR15338530 (log10 counts)",
     ylab="SRR15338531 (log10 counts)",
     main="Replicate Scatter Plot")

abline(0,1,col="red",lwd=2)

```

### why scatterplot is not a good solution, it shows trend, doesn't ensure reproducibility. Low expressed genes shows more variance


#MA plots -

M = log fold change

A = average expression

This reveals systematic shifts between replicates.

```

M <- log2((df$Count1 + 1)/(df$Count2 + 1))
A <- 0.5 * log2((df$Count1 + 1) * (df$Count2 + 1))

plot(A, M,
     pch=16, cex=0.4,
     xlab="A (Average log2 expression)",
     ylab="M (log2 fold change)",
     main="MA Plot")

abline(h=0, col="red", lwd=2)


df$mean <- rowMeans(df[,2:4])
df$variance <- apply(df[,2:4], 1, var)


plot(log10(df$mean + 1),
     log10(df$variance + 1),
     pch=16, cex=0.5,
     xlab="log10(Mean + 1)",
     ylab="log10(Variance + 1)",
     main="Mean–Variance Relationship (log scale)")

abline(h=0, col="red", lwd=2)

```

### What you want to see: Cloud centered around M = 0


