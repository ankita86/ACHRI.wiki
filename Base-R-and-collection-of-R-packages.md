**# R essential for Biologists -**

***
This practice lesson is a part of e-book Hands-On Programming with R by Garrett Grolemund
**[R-learning](https://rstudio-education.github.io/hopr/basics.html#functions)**

**Base R -**

Collection of R functions that gets loaded every time you start R. These functions provide the basics of the language, and you don’t have to load a package before you can use them.

```
## base functions

?sqrt
?mean

## base datasets to practice
## list datasets available in R
data()

data(iris) #using R datasets
OR
iris

```

**Many of R’s most useful functions do not come preloaded when you start R, but reside in packages that can be installed on top of R.**


**Learn about -**

* About installing R packages

* Why they need to be installed?

* How to find functions contained in the package?



An R package bundles together useful functions, help files, and data sets. You can use these functions within your own R code once you load the package they live in.



Collection of packages hosted on the CRAN site.

Installing a package doesn’t place its functions at your fingertips just yet: it simply places them in your hard drive. To use an R package, you next have to load it in your R session with the command library("ggplot2").

To see what this does, try an experiment. First, ask R to show you the qplot function. R won’t be able to find qplot because qplot lives in the ggplot2 package, which you haven’t loaded:

```
qplot
```

## Error: object 'qplot' not found

Now, install and load ggplot2,


```
install.packages("ggplot2") #installing package
library(ggplot2) #loading package
qplot #using ggplot2's function

```

Help with R packages and it's functions

```
??ggplot2
```


Getting help with packages -
Luckily, each R function comes with its own help page, which you can access by typing the function’s name after a question mark. For example, each of these commands will open a help page. Look for the pages to appear in the Help tab of RStudio’s bottom-right pane:

```
?sample
?mean
?sqrt

```

**If a function comes in an R package, R won’t be able to find its help page unless the package is loaded.**

Updating packages -
Package authors occasionally release new versions of their packages to add functions, fix bugs, or improve performance.

```
update.packages(c("ggplot2", "reshape2", "dplyr"))
```

[Learn about installing packages from anywhere](https://rstudio-education.github.io/hopr/packages2.html)
