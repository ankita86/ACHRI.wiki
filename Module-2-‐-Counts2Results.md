# # Now, we are ready for RNA-Seq Foundational Course Module 2- Counts2Results

From Module 1, your practice or homework is to finish downloading, mapping and structure the gene count data (input for input for differential expression analysis) of all 6 samples from the study. 

**Publication**: Kyrousi C, O'Neill AC, Brazovskaja A, He Z et al. Extracellular _LGALS3BP_ regulates neural progenitor position and relates to human cortical complexity. Nat Commun 2021 Nov 2;12(1):6298. PMID: [34728600](https://www.ncbi.nlm.nih.gov/pubmed/34728600)


### **GEO - (GSE181405):** [GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE181405)

**We did some test runs of downloading, mapping and creating input for differential expression analysis in the class. **If you are not able to finish creating the input for Module 2 i.e. counts folder, you can download counts folder from ARC using Globus. ****

### Data required - 

## Create a folder on your PC named - "RNASeqWorkshop2026_Bundle" and copy counts folder inside the directory

<img width="884" height="103" alt="image" src="https://github.com/user-attachments/assets/218a8f73-bf0c-454d-aa90-d3cec67e21f8" />

<img width="929" height="282" alt="image" src="https://github.com/user-attachments/assets/3c74a1bd-fcd4-4e2a-80c2-d3983badea08" />



# Setting up R for analysis -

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


