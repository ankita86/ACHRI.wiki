### Note: Process Part 1: Download RNASeq raw counts in R (GSE181405) to continue the part 2. These tutorials are made in different parts for the ease of understanding


# Operating on rows and columns

```
# Data processing essentials -> double brackets and dollar sign

raw$GSM5501779 ## extract column with dollar sign

### extracting rows and columns using double brackets
## raw[row,column] ## structure

raw[, 'GSM5501779'] ## case sensitive
raw[, 1]

## deleting a column
raw[,-1]

## deleting multiple columns
 raw<-raw[,-c(1,2)]

## deleting based on the column name
raw_new <- subset(raw, select = -GSM5501788)

dim(raw)
dim(raw_new)

#Ordering columns
#iris[order(iris$Sepal.Length), ]


```


#  Subset and modify data frame data based on conditions

```

## add maximum value of a gene in a new column named new or in other words find max of a row/gene.


# apply() is an R function that applies a function to rows or columns of a matrix or data frame.
# The second argument (1) tells R to operate row-wise (use 2 for column-wise).
# max is the function being applied, meaning the maximum value of each row is calculated.

raw$max <-apply(raw, 1, max)
head(raw)

```

```

##change column name
colnames(raw)[colnames(raw) == "GSM5501779"] <- "Organoid_day_17_rep1"

##change the name of multiple columns at once
colnames(raw)[c(2, 3)] <- c("Organoid_day_17_rep2", "Organoid_day_17_rep3")

```

```
## filter dataset based on a condition and write output in a file

filtered_genes <- raw[raw$Organoid_day_17_rep1 > 10, ]
dim(filtered_genes)

# Multiple conditions 
#filtered_genes <- raw[raw$Organoid_day_17_rep1 == 0 | raw$Organoid_day_17_rep1 > 10, ]

# dim(raw[raw$Organoid_day_17_rep1 == 0 | raw$Organoid_day_17_rep1 > 10, ])
#[1] 33936    20

### Writing an output 
write.csv(filtered_genes, "filtered_genes.csv", row.names = FALSE)

#Just filter gene names
genes_of_interest<-rownames(filtered_genes)

```
# Save variables to be used later

```
#extract data for first three samples and save it in a separate variable  and get data ready for plotting as a test
data_plot <- raw[, c(1,2,3)]

# rename column names
colnames(data_plot)[c(1,2, 3)] <- c("Rep1", "Rep2", "Rep3")

#add another column "expression_status" based on a condition
data_plot$expression_status<- ifelse(rowMeans(data_plot) >= 20, 
                                      "Expressed", "Not selected")
# subset data for ease of plotting
data_plot<-data_plot[1:200, ]

#save variable
save(data_plot, file="plot.RData")

# check saveRDS
```

Read more: [Saving and Loading Data in R](https://rstudio-education.github.io/hopr/dataio.html#dataio)


