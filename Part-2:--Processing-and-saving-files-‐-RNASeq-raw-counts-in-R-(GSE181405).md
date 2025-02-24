## Note: Process Part 1: Download RNASeq raw counts in R (GSE181405) to continue the part 2. These tutorials are made in different parts for the ease of understanding 

##Data processing -> double brackets and dollar sign

## operating on rows and columns

raw$GSM5501779 ## extract column with dollar sign
raw[, 'GSM5501779'] ## case sensitive
raw[, 1]
raw[,-1]
raw_new <- subset(raw, select = -GSM5501788)
dim(raw)
dim(raw_new)

Ordering columns
#iris[order(iris$Sepal.Length), ]


x = iris$Sepal.Length
y = iris$Sepal.Width



## subset data based on conditions

##filter genes for a sample with thresholds
raw[raw$GSM5501779==0,  ]
raw[raw$GSM5501779>10,  ]



# In base iris dataset, extract sepal width of virginica species
#iris$Sepal.Width[iris$Species =="virginica"]


## adding a  column and populating it based on a condition
iris$new <- NA
iris$new[iris$Species=="virginica"] <- "interested"

### complex exercise using logical operators

## find species - setosa and sepal width is greater than 5 -
## difference between = and ==
iris$Species == "setosa"  & iris$Sepal.Width >0.5
my_value <-iris$Species == "setosa"  & iris$Sepal.Width >0.5
iris[my_value, ]
iris$Sepal.Width[my_value]
iris$Sepal.Width[my_value] <- 0



##%in% is the only operator that does not do normal element-wise execution. if it finds element in returns, %in% tests whether the value(s) on the left side are in the vector on the right side.
"setosa" %in% iris$Species
 c("setosa", "metosa") %in% iris$Species


