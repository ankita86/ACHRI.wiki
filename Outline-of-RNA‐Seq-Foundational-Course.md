### Introduction to RNA-seq

* Overview of RNA-seq methodology
* Key considerations in experimental design beyond the number of replicates (e.g., batch effects, library preparation, sequencing depth)

### Data Acquisition and Preprocessing requirement 

* Understanding file formats and metadata (GEO)
* Recognizing different data types available (raw FASTQ, processed counts, normalized data) in GEO
* Evaluating whether to process data from scratch or use available count data


### From Alignment to Counts

* Downloading raw FASTQ files from the SRA 
* Quality filters and alignment
* Generating raw count files from BAM alignment files

### Exploring Raw Counts

* Generating histograms from raw counts
* Understanding count distributions (Normal, Poisson, and Binomial)

### Basic Data Exploration and Quality Assessment

* Boxplots, kaboxplot , shistogram for detecting potential sample outliers
* Understanding technical vs. biological variability in the dataset
* Interpreting the MA plot (log-fold change vs. mean expression) – Why scatterplots and correlation are not the best tools to detect replication problems.

### Differential Gene Expression Analysis

* Setting up the R environment (RStudio, required packages)
* Organizing count matrices and metadata
* Why raw counts are required
* Normalization (estimating size factors)
* Running differential expression analysis and interpreting outputs

### Interpreting Results

* Understanding volcano plots, p-values, and adjusted p-values (FDR)
* Why use multiple testing correction (FDR) instead of just p-values?

### Variance and Shrinkage

* Conceptual understanding of variance estimation
* Shrinkage in fold-change estimation and its importance in small-sample RNA-seq

### Data Visualization and Dimensionality Reduction

* Comparison of log normalization vs. rlog normalization
* Performing and interpreting PCA
* Clustering and sample-to-sample distance analysis
* Identifying batch effects and biological grouping

### Functional Interpretation [Optional]

* Gene Ontology (GO) and Gene Set Enrichment Analysis (GSEA)
* Tools and resources for enrichment analysis
