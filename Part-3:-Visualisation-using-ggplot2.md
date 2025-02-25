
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





