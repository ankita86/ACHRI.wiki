## Learning Objective: False positives in a random or data with same distribution,  How P-values are distributed when they come from two different distributions


### CREATE A RANDOM DATASET OF GENE EXPRESSION VALUES FOR 10K GENES FOR TWO GROUPS (EACH 3 REPLICATES) AND FIND PROPORTION OF SIGNIFICANT P-values (>0.05) i.e False Positives and draw a histogram.

### 1st case: Both groups has random expression data for 10K genes. Assume: 1st case: two WT mice groups - Data assumption: same underlying distribution /no difference / no biological difference.

### So statistically: H0: is TRUE for all 10,000 genes. There is no real biological difference. So any significant gene you detect is a false positive. 

### 2nd case: Samples from two distributions - say two kinds of mice here - WT and Drug treated. 



```

## -------------------------------
## EXERCISE : False positives in gene expression
## -------------------------------

set.seed(123)  # for reproducibility

# Parameters
n_genes <- 10000
n_rep <- 3
alpha <- 0.05

# 1. Simulate gene expression data
# No true difference between groups, same distribution - same mean and sd
groupA <- matrix(
  rnorm(n_genes * n_rep, mean = 10, sd = 2),
  nrow = n_genes,
  ncol = n_rep
)

groupB <- matrix(
  rnorm(n_genes * n_rep, mean = 10, sd = 2),
# rnorm(n_genes * n_rep, mean = 8, sd = 3),
  nrow = n_genes,
  ncol = n_rep
)



################# DISTRIBUTION ##############################################################
# Mean per gene
meanA <- rowMeans(groupA)
meanB <- rowMeans(groupB)

# Density
densA <- density(meanA)
densB <- density(meanB)

# Define combined x-limits
x_range <- range(c(densA$x, densB$x))
y_range <- range(c(densA$y, densB$y))

# Plot A first with full limits
plot(
  densA,
  col = "blue",
  lwd = 2,
  xlim = x_range,
  ylim = y_range,
  main = "Density Curves of Gene Expression",
  xlab = "Mean Expression per Gene"
)

# Add B
lines(densB, col = "red", lwd = 2)

legend(
  "topright",
  legend = c("Group A (mean=10, sd=2)",
             "Group B (mean=20, sd=3)"),
  col = c("blue", "red"),
  lwd = 2
)

################### P-values - Significance and Histogram


# 2. Perform gene-wise t-tests
pvals <- apply(
  cbind(groupA, groupB),
  1,
  function(x) {
    t.test(x[1:n_rep], x[(n_rep + 1):(2 * n_rep)])$p.value
  }
)

# 3. Proportion of false positives
false_positive_prop <- mean(pvals < alpha)

cat("Proportion of significant p-values (false positives):",
    false_positive_prop, "\n")

# 4. Plot histogram of p-values
hist(
  pvals,
  breaks = 50,
  col = "steelblue",
  border = "white",
  main = "Histogram of P-values (No True Difference)",
  xlab = "P-value"
)

abline(v = alpha, col = "red", lwd = 2, lty = 2)
```

