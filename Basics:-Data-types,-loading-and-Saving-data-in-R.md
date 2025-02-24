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
sum(test_1)
```
```
sum(test_2)
```

# Doubles and Integers:


**In general, R will save any number that you type in R as a double.**

You can specifically create an integer in R by typing a number followed by an uppercase L. For example:

```
int <- c(-1L, 2L, 4L)
```
Matrices -

Matrices store values in a two-dimensional array, just like a matrix from linear algebra.

```
m <- matrix(test_1, nrow = 2) # matrix will fill up the matrix column by column by default

## but you can change the behaviour
m <- matrix(die, nrow = 2, byrow = TRUE)
```

**Notice that changing the dimensions of your object will not change the type of the object, but it will change the object’s class attribute:**


```
dim(test_1) <- c(2, 3)

test_1

typeof(test_1)

class(test_1)
```

