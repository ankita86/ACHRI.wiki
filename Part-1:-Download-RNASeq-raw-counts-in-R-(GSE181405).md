[GEO Dataset](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE181405) 

<html>
<body>
<!--StartFragment-->

Bulk RNA sequencing was performed in wild-type cerebral organoids grown in vitro or 17-158 days. Three biological replicates were employes at each timepoint, and randomization was performed in advance of library preparations.

<!--EndFragment-->
</body>
</html>

[Raw RNASeq counts available for download](https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE181405&format=file&file=GSE181405_raw_counts_GRCh38.p13_NCBI.tsv.gz)

Suggested reading : [Loading and Saving Data in R](https://rstudio-education.github.io/hopr/dataio.html)



Download and read the file in R -

```
getwd() #working directory

setwd("C:/Users/ankita/OneDrive - University of Calgary/Desktop/Raw_counts") ## set directory path to the desired location


#Import through RStudio web interface -
#GSE181405_raw_counts_GRCh38.p13_NCBI <- read.delim("C:/Users/ankita/OneDrive - University of Calgary/Desktop/Raw_counts/GSE181405_raw_counts_GRCh38.p13_NCBI.tsv", row.names=1)

Read through R console -
#Setting the argument stringsAsFactors to FALSE will ensure that R saves any character strings in your data set as character strings, not factors.
raw <- read.table("GSE181405_raw_counts_GRCh38.p13_NCBI.tsv", sep="\t", header=T, stringsAsFactors = F, row.names=1)
##check data format
head(raw)
rownames(raw)
colnames(raw)
class(raw)

## processing data frame with multiple data types
data(iris)

```

![image](https://github.com/user-attachments/assets/b03b1e4d-6dbe-49c8-a0c8-c1136bce975c)

#for comma-separated files 
#test <- read.csv("poker.csv")


