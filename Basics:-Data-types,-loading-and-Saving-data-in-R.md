**# R essential for Biologists -**

***
This practice lesson is a part of e-book Hands-On Programming with R by Garrett Grolemund
**[R-learning](https://rstudio-education.github.io/hopr/basics.html#functions)**


For complete reading, refer to - [Data types in R](https://rstudio-education.github.io/hopr/r-objects.html)

_"this exercise will teach you how R stores data, and how you can assemble—or disassemble—your own data sets. You will also learn about the various types of objects available for you to use in R (not all R objects are the same!). Consider this exercise a rite of passage; by doing it, you will become an expert on storing data in R."_

![image](https://github.com/user-attachments/assets/e4bb9e17-b63a-4680-b2af-3888ec43bb1f)

# Atomic vectors : Grouping values of data with "c" function

Each atomic vector stores its values as a one-dimensional vector, and each atomic vector can only store one type of data. You can save different types of data in R by using different types of atomic vectors.

```
test_1 <- c(1, 2, 3, 4, 5, 6)
```

You can also make an atomic vector with just one value


```
five <- 5

five 

is.vector(five)

length(five)

```

Altogether, R recognizes six basic types of atomic vectors: doubles, integers, characters, logicals, complex, and raw.


```

test_2 <- c("1", "2", "3", "4", "5", "6")

#try:
typeof(test_1) # R what type of object an object is with typeof
typeof(test_2)

```
```
#try

sum(test_1)
```

```
#try

sum(test_2)
```

# Doubles and Integers:


**In general, R will save any number that you type in R as a double.**

You can specifically create an integer in R by typing a number followed by an uppercase L. For example:

```
int <- c(-1L, 2L, 4L)
```

# Logicals
Logical vectors store TRUEs and FALSEs, R’s form of Boolean data. Logicals are very helpful for doing things like comparisons:

```
3 > 4

logic <- c(TRUE, FALSE, TRUE)

logic
```



# Matrices -

Matrices store values in a two-dimensional array, just like a matrix from linear algebra.

```
m <- matrix(test_1, nrow = 2) # matrix will fill up the matrix column by column by default

## but you can change the behaviour
m <- matrix(test_1, nrow = 2, byrow = TRUE)

```

**Notice that changing the dimensions of your object will not change the type of the object, but it will change the object’s class attribute:**
typeof returns the low-level type of an object, describing how the data is stored internally. It returns the higher-level classification of an object, which determines how it behaves in R.

```
dim(test_1) <- c(2, 3)

test_1

typeof(test_1)

class(test_1)

```

# Data Frames - 
**They are far and away the most useful storage structure for data analysis.**

**You can think of a data frame as R’s equivalent to the Excel spreadsheet because it stores data in a similar format.**

Data frames group vectors together into a two-dimensional table. Each vector becomes a column in the table. As a result, each column of a data frame can contain a different type of data; but within a column, every cell must be the same type of data, as in Figure below -


![image](https://github.com/user-attachments/assets/540ee9ca-af12-4b02-a8ec-0ec537eaa94f)

Give data.frame any number of vectors, each separated with a comma. Each vector should be set equal to a name that describes the vector. You’ll need to make sure that each vector is the same length 


```
df <- data.frame(face = c("ace", "two", "six"),  
  suit = c("clubs", "clubs", "clubs"), value = c(1, 2, 3))
df

```

# Other important concepts - The attribute system lets R represent more types of data than just doubles, integers, characters, logicals, complexes, and raws.

**[Dates and Times](https://rstudio-education.github.io/hopr/r-objects.html)**


## Factors -


Factors are R’s way of storing categorical information, like ethnicity or eye color. Think of a factor as something like a gender; it can only have certain values (male or female).

To make a factor, pass an atomic vector into the factor function. R will recode the data in the vector as integers and store the results in an integer vector. 


```

gender <- factor(c("male", "female", "female", "male"))

typeof(gender)

class(gender)

attributes(gender)


```