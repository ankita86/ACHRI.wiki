
```
#load data
load("plot.Rdata")
```

```
#Visualisation using base plotting function

?plot

## plotting in "base R"
plot(Rep1, Rep2)
```

## use instead a package ggplot2
## "aesthetic mappings" describe how data is mapped

#install.packages('ggplot2')
library(ggplot2)
?ggplot2
help(package = ggplot)

ggplot(data=data_plot, mapping=aes(x = Rep1,
                              y = Rep2)) +
  geom_point()

ggplot(data=data_plot, mapping=aes(x = Rep1,
                              y = Rep2)) +
  geom_point(mapping=aes(shape=expression_status))


ggplot(data=data_plot, mapping=aes(x = Rep1,
                              y = Rep2)) +
  geom_point(mapping=aes(col=expression_status))

## if you get ahead, try tinkering around
## come back together as a class and share what we found
## google around ggplot2 cheat sheets
colnames(iris)
ggplot(data=iris, mapping=aes(x = Sepal.Width,
                              y = Petal.Width)) +
  geom_point(mapping=aes(col=Species)) +
  facet_grid(. ~ Species) +
  geom_smooth(method='lm')


