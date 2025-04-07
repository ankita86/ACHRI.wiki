**Load data saved previously in Part 2 -**

```
#load data
load("plot.Rdata")
```

```
#Visualisation using base plotting function

?plot

## plotting in "base R"'
plot(data_plot$Rep1, data_plot$Rep2)
```

```
# use package ggplot2 for interactive options
# install.packages('ggplot2')
# "aesthetic mappings" describe how data is mapped
# "+" sign -> to add functions over existing visualisation 


library(ggplot2)
?ggplot2
help(package = ggplot2)

#aes() - short for aesthetics
# which variables to map

```

```

ggplot(data=data_plot, mapping=aes(x = Rep1,
                              y = Rep2)) +
  geom_point()

```

```

ggplot(data=data_plot, mapping=aes(x = Rep1,
                              y = Rep2)) +
  geom_point(mapping=aes(shape=expression_status))

```

```

ggplot(data=data_plot, mapping=aes(x = Rep1,
                              y = Rep2)) +
  geom_point(mapping=aes(color=expression_status))

```



```
ggplot(data=data_plot, mapping=aes(x = Rep1,
                              y = Rep2)) +
  geom_point(mapping=aes(col=expression_status))

```


```

# Add geom_smooth function to add a trend line -

ggplot(data=data_plot, mapping=aes(x = Rep1,
                              y = Rep2)) +
  geom_point(mapping=aes(col=expression_status)) +
  facet_grid(. ~ expression_status) +
  geom_smooth(method='lm')


```

![image](https://github.com/user-attachments/assets/c86e058a-4810-4315-8702-652f9f651eee)
[Reference](https://www.sharpsightlabs.com/blog/geom_smooth/)
