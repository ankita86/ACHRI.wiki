
## CREATE A RANDOM DATASET OF GENE EXPRESSION VALUES FOR 10K GENES FOR TWO GROUPS (EACH 3 REPLICATES) AND FIND PROPORTION OF SIGNIFICANT P-values (>0.05) i.e False Positives and draw a histogram.

```

## -------------------------------
## EXERCISE: False positives in gene expression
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
  nrow = n_genes,
  ncol = n_rep
)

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

```
abline(v = alpha, col = "red", lwd = 2, lty = 2)



