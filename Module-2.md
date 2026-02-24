## Create a folder on your PC named - "RNASeqWorkshop2026_Bundle" and copy counts folder inside the directory

<img width="905" height="392" alt="image" src="https://github.com/user-attachments/assets/88dd488a-507d-46ef-8219-10abaa7e7dfe" />



ggplot2 is from CRAN.

```
install.packages("ggplot2")

```

Then load it:

```
library(ggplot2)
```

### ### DESeq2 is from Bioconductor, not CRAN.

First install BiocManager (only once):
```
install.packages("BiocManager")
```

```
BiocManager::install("DESeq2")
```
Load it:

```
library(DESeq2)
```


