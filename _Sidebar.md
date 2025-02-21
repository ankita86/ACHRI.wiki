**# R essential for Biologists -**

***
This practice lesson is a part of e-book Hands-On Programming with R by Garrett Grolemund
**[R-learning](https://rstudio-education.github.io/hopr/basics.html#functions)**


# Data structure - vector
##create an object and check panel on the right-hand side once you create an object

 Part 1:
```
1:6

dice <- 1:6

Sampling <- sample(dice, size = 2)

Sample(dice, size = 2, replace = TRUE)
```


**# What if you want to roll the dice again and again, then iterative typing is not an ideal thing to do -**

```
die <- 1:6

dice <- sample(die, size = 2, replace = TRUE)

sum(dice)
```


_**# Writing a simple function named roll - easier to use your code if you wrapped the entire function into its own function**_

```
roll <- function() {
  die <- 1:6
  dice <- sample(die, size = 2, replace = TRUE)
  sum(dice)
}
```


**# Calling a function  When you’re finished writing a function,**

**# the function will work like this: each time you call roll(), R will return the sum of rolling two dice:**

```
roll()
```

**# Ways to pass arguments or inputs to a function**

**# What if we removed one line of code from our function and changed the name die to bones, like this?**

```
roll2 <- function() {
  dice <- sample(bones, size = 2, replace = TRUE)
  sum(dice)
}
```

```
roll2()
```
**Now I’ll get an error when I run the function. The function needs the object bones to do its job, but there is no object named bones to be found:**

**ERROR MESSAGE -**
Error in sample(bones, size = 2, replace = TRUE) : 
object 'bones' not found



## FLEXIBILITY - USER CAN SUPPLY VALUES TO VARIABLES IN A FUNCTION

***


You can supply bones when you call roll2 if you make bones an argument of the function. To do this, put the name bones in the parentheses that follow function when you define roll2:


WAY 1 : 

```
roll2 <- function(bones) {
  dice <- sample(bones, size = 2, replace = TRUE)
  sum(dice)
}
```

Calling function: 

```
roll2(bones=1:6)
```


WAY 2: 

By giving bones argument a default value.

```

roll2 <- function(bones = 1:6) {
  dice <- sample(bones, size = 2, replace = TRUE)
  sum(dice)
}
```

Calling function: 
```
roll2()
```

# Understanding components of a function

***

![image](https://github.com/user-attachments/assets/eacc3cd4-4e73-49fe-b7eb-facef6d113e1)

