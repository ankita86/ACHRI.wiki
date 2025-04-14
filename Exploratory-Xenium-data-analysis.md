**# Load required libraries**

```
library(dplyr)
library(readr)
```

# Load data


* More about read_csv -> https://r4ds.had.co.nz/data-import.html

* When you run read_csv() it prints out a column specification that gives the name and type of each column. That’s an important part of readr, which we’ll come back to in parsing a file.

* read_csv() uses the first line of the data for the column names, which is a very common convention.

* Sometimes there are a few lines of metadata at the top of the file. You can use skip = n to skip the first n lines; or use comment = "#" to drop all lines that start with

```
cells <- read_csv("cells.csv")
transcripts <- read_csv("transcripts.csv")
```

Details about column names of cells and transcripts file -> https://www.10xgenomics.com/support/software/xenium-onboard-analysis/1.9/analysis/xoa-output-understanding-outputs

```
dim(cells)
```
#[1] 59935    10

```
dim(transcripts)
```

[1] 16223926       10

```
colnames(cells)

```

[1] "cell_id"                    "x_centroid"                 "y_centroid"                 "transcript_counts"         
[5] "control_probe_counts"       "control_codeword_counts"    "unassigned_codeword_counts" "total_counts"              
[9] "cell_area"                  "nucleus_area"              
 

```
colnames(transcripts)
```

 [1] "transcript_id"    "cell_id"          "overlaps_nucleus" "feature_name"     "x_location"       "y_location"      
 [7] "z_location"       "qv"               "fov_name"         "nucleus_distance"



# FILTER TRANSCRIPT DATA 

**Filter transcripts by quality, cell id and feature name**

```
filtered_transcripts <-transcripts %>% filter(qv >20 |  cell_id !="UNASSIGNED")
```

```
unique(transcripts$feature_name)
```

Exclude control probes and other identifiers other than gene name -


```
unique(transcripts$feature_name)
```

```
exclude_patterns <- grepl("BLANK|NegControl|Probe", filtered_transcripts$feature_name, ignore.case = TRUE)
filtered_transcripts <- filtered_transcripts[!exclude_patterns, ]
```

```
unique(filtered_transcripts$feature_name)

```

```
dim(filtered_transcripts)

```


##  MATCH CELL IDs of transcript and cell files

```
filtered_cells<-cells[cells$cell_id %in% filtered_transcripts$cell_id, ]
dim(filtered_cells)

```


# SCATTER PLOT - TISSUE 


Extract cell positions and save it in a dataframe named pos and assign rownames to pos dataframe

```
pos <- filtered_cells[, c('x_centroid', 'y_centroid')]
rownames(pos) <- filtered_cells$cell_id
```
