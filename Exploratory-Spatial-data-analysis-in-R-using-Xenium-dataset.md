**# Load required libraries**

```
install.packages(c("dplyr", "readr"))

library(dplyr)
library(readr)
```


**Data resource -  https://www.10xgenomics.com/datasets/xenium-in-situ-analysis-of-alzheimers-disease-mouse-model-brain-coronal-sections-from-one-hemisphere-over-a-time-course-1-standard**

# Load data


* More about read_csv -> https://r4ds.had.co.nz/data-import.html

* When you run read_csv() it prints out a column specification that gives the name and type of each column. That’s an important part of readr, which we’ll come back to in parsing a file.

* read_csv() uses the first line of the data for the column names, which is a very common convention.

* Sometimes there are a few lines of metadata at the top of the file. You can use skip = n to skip the first n lines; or use comment = "#" to drop all lines that start with


```
cells <- read_csv("cells.csv")

```

![image](https://github.com/user-attachments/assets/8e36a0a2-3bd7-4411-ad11-12ee4f845e59)


```
transcripts <- read_csv("transcripts.csv")
```


![image](https://github.com/user-attachments/assets/d160bed3-03be-4490-9b9e-2861fd4f8cb4)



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


Extract cell positions and save it as a dataframe named pos and assign rownames to pos dataframe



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

![image](https://github.com/user-attachments/assets/2df3505f-ee4e-489e-b8ff-d894b58562c3)


* In image coordinates (like Xenium or microscope images): The Y-axis starts at the top (Y = 0 at the top of the image and increases going down).

![image](https://github.com/user-attachments/assets/a402b604-e799-492f-8b10-e618d54ce512)


* pos$y_centroid is the original Y position (in R, lower = lower on screen).

* max(pos$y_centroid) finds the maximum Y value, i.e., the bottom edge of your tissue.

* Subtracting pos$y_centroid from that max: Makes low Y values become high, Makes high Y values become low, thus flipping the tissue vertically.


## OVERLAY TRANSCRIPTS OVER CELLS

**Think of it like this:**

* Transcripts are little dots scattered across the tissue — each transcript has its own (x, y) coordinate (from x_location, y_location).

* Cells are larger objects (polygons or blobs), and their centroid helps in visualisation

* Nucleus boundaries are determined by a nucleus segmentation algorithm that runs on the nuclei-stained (DAPI) morphology image. Cell boundaries are either determined by 1) expanding the nucleus boundaries 5 µm or until the expanded boundary hits another cell, or 2) using boundary and interior cell stains.

* Each transcript is assigned to a cell ID if its (x, y) location falls within that cell's segmentation mask.

* If a transcript does not fall within any cell mask, it is considered unassigned or background.



```

##Set gene of interest
gene_of_interest <- "Gad1"

# Filter transcripts for that gene
gene_expr <- transcripts %>%
  filter(feature_name == gene_of_interest)

# Flip Y-axis to match cell plot (if needed)
gene_expr$y_flipped <- max(transcripts$y_location) - gene_expr$y_location

# Flip cell Y-coordinates to match same orientation
cells_flipped <- data.frame(
  x = filtered_cells$x_centroid,
  y = max(filtered_cells$y_centroid) - filtered_cells$y_centroid
)


# Plot all cells as background (gray)
plot(cells_flipped$x, cells_flipped$y, pch=".", col="gray80", asp=1,
     main=paste("Cells expressing transcripts of", gene_of_interest), xlab="X", ylab="Y")

# Add transcripts as colored dots
points(gene_expr$x_location, gene_expr$y_flipped, col="yellow", pch=20, cex=0.5)


```

## Create a Field of View (FOV)


```

# Define Custom FOV Boundaries (X and Y range)
X_MIN <- 3618.6296107675
X_MAX <- 4922.86310124214

Y_MIN <- 1481.47819198366
Y_MAX <- 2830.68454119001



### Create a new column "FOV_ID" based on the custom region (a bounding box)
filtered_cells <- filtered_cells %>%
  mutate(FOV_ID = (x_centroid >= X_MIN & x_centroid <= X_MAX & 
                   y_centroid >= Y_MIN & y_centroid <= Y_MAX))


transcripts <- transcripts %>%
  mutate(FOV_ID = (x_location >= X_MIN & x_location <= X_MAX & 
                   y_location >= Y_MIN & y_location <= Y_MAX))

# Filter cells and transcripts within this FOV region			   
### cells[which(cells$FOV_ID ==TRUE), ]
cells_FOV <- filter(filtered_cells , FOV_ID == TRUE)


pos <- cells_FOV[, c('x_centroid', 'y_centroid')]
rownames(pos) <- cells_FOV$cell_id


# Flip Y-axis (180° flip along X-axis)
flipped_pos <- data.frame(
  x = pos$x_centroid,
  y = max(pos$y_centroid) - pos$y_centroid
)


# Plot
plot(flipped_pos, pch = ".", asp = 1, main = "Tissue (Flipped)", xlab = "X", ylab = "Y")


```

## Spatial gene expression - connecting cells and GEX

```

library(Matrix)

# Load sparse matrix (GEX counts)
gex_matrix <- readMM("cell_feature_matrix/matrix.mtx.gz")

# Load gene names
features <- read.delim("cell_feature_matrix/features.tsv.gz", header=FALSE)
rownames(gex_matrix) <- features$V2  # Assign gene names as row names

# Load cell metadata
barcodes <- read.delim("cell_feature_matrix/barcodes.tsv.gz", header=FALSE)
colnames(gex_matrix) <- barcodes$V1  # Assign cell IDs as column names

# Check data
dim(gex_matrix)  # Genes x Cells
head(gex_matrix[,1:5])  # First few columns (cell-wise gene counts)



# Normalize per cell (library size normalization)
library_size <- Matrix::colSums(gex_matrix)
expr_norm <- t(t(gex_matrix) / library_size) * 1e4  # CPM scaling

# Optionally log-transform
expr_log <- log1p(expr_norm)  # log(1 + CPM)


selected_cells <-filtered_cells[filtered_cells$cell_id %in% colnames(gex_matrix), ]
selected_cells <- selected_cells[match(colnames(gex_matrix), selected_cells$cell_id), ]



# Plot Gene expression

# Load ggplot2
library(ggplot2)

# Step 1: Choose your gene
gene_name <- "Gfap"

# Step 2: Extract expression values and coordinates
gene_expression <- gex_matrix[gene_name, ]  # from normalized matrix

# Step 3: Combine expression and coordinates
filtered_cells$expression <- gene_expression[match(filtered_cells$cell_id, colnames(expr_norm))]

# Step 4: Flip y-coordinates for image-style plotting
filtered_cells$y_flipped <- max(filtered_cells$y_centroid) - filtered_cells$y_centroid

# Step 5: Plot using ggplot2
ggplot(filtered_cells, aes(x = x_centroid, y = y_flipped, color = expression)) +
  geom_point(size = 0.75) +
  scale_color_gradient(low = "white", high = "red") +
  coord_fixed() +
  theme_minimal() +
  labs(
    title = paste("Spatial expression of", gene_name),
    x = "X", y = "Y", color = "Expression"
  )

```

_Considering resegmenting a cell - Check masks files in Xenium_

