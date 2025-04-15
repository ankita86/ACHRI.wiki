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


# SCATTER PLOT OF TISSUE


Extract cell positions and save it in a dataframe named pos and assign rownames to pos dataframe

```
pos <- filtered_cells[, c('x_centroid', 'y_centroid')]
rownames(pos) <- filtered_cells$cell_id
```


```
# Flip Y-axis (180° flip along X-axis)
flipped_pos <- data.frame(
  x = pos$x_centroid,
  y = max(pos$y_centroid) - pos$y_centroid
)


# Plot
plot(flipped_pos, pch = ".", asp = 1, main = "Tissue (Flipped)", xlab = "X", ylab = "Y")

```
### Logic of flipping axis -

* In R plotting and ggplot2 by default: The Y-axis starts at the bottom (low Y at bottom, high Y at top).

* In image coordinates (like Xenium or microscope images): The Y-axis starts at the top (Y = 0 at the top of the image and increases going down).

* pos$y_centroid is the original Y position (in R, lower = lower on screen).

* max(pos$y_centroid) finds the maximum Y value, i.e., the bottom edge of your tissue.

* Subtracting pos$y_centroid from that max: Makes low Y values become high, Makes high Y values become low, thus flipping the tissue vertically.