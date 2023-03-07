**Continued from workshop I....**

### **We aim to build or create more complex patterns or regular expression for data parsing using a text editor.**

### Objectives for the workshop -

1.	The gene annotation file will be processed using a text editor, and the number of lines will be reduced from 3.41 million to 20K [selecting protein coding genes only].
2.	Exclusion of additional/auxiliary information in the file to convert a 9-column file into a 4-column file that contains information about chromosome, coordinates, and gene name. We discussed the limitations of Excel in this scenario.
3. Understanding limitations of a text editor. 



## **Exercise 1: Extract only “gene” feature from the annotation file**

We need to target keyword "gene" in the third column. We need to be specific here otherwise we'll pick up non-specific matches as well.
** – MULTIPLE WAYS TO DO SAME TASK :\b, \t**

**Output: 3.4M to 62.7K lines**


Note: This could be a memory intensive step, so your computer might hang. It took 6 minutes on my computer to cut bookmarked lines (64 bit, 16 Gb RAM). Try cut/copy bookmarked lines (instead of removing bookmarked lines) and paste in a new file. Close the original file without saving it. Un-bookmarked lines are far more in number than bookmarked lines. If this step is taking time, please download the processed file from the link below for further downstream processing -

**[Annotation file with gene feature](https://github.com/ankita86/ACHRI/blob/main/Workshop2_allgenes.txt)**



**Observe differences in three different lines of a gene annotation file.**

 * Even the row numbers are much lesser than complete file, still it is difficult to process using excel.
 * Genes names are trapped between other fields
* Number of fields in col 9 vary (separated by ;)

chr1	HAVANA	gene	65419	71585	.	+	.	gene_id "ENSG00000186092.7"; gene_type "protein_coding"; gene_name "OR4F5"; level 2; hgnc_id "HGNC:14825"; havana_gene "OTTHUMG00000001094.4"; **[No tag present]**

chr1	HAVANA	gene	1232237	1235041	.	+	.	gene_id "ENSG00000176022.7"; gene_type "protein_coding"; gene_name "B3GALT6"; level 2; hgnc_id "HGNC:17978"; **tag "retrogene";** havana_gene "OTTHUMG00000001813.3";

chr1	HAVANA	gene	11806096	11848079	.	+	.	gene_id "ENSG00000011021.23"; gene_type "protein_coding"; gene_name "CLCN6"; level 2; hgnc_id "HGNC:2024"; **tag "ncRNA_host"; tag "overlapping_locus";** havana_gene "OTTHUMG00000002299.8";





## **Exercise 2: Extract lines with protein coding genes**

(a) Use: Bookmark and remove unmarked lines
(b) Count number of lines

**This will narrow down dataset to ~20K.**


**Practice exercise to understand the difference between {}, [], () in regex, Illustrated by an example -**



## **_Let's understand the use of different brackets in regular expressions_**

Copy and paste - **banana_aaaa** in a text file

[] --> anything in between that matches

{} --> occurrence of alphabets and letters

() --> represents remembered matches




## **Exercise 3: Remove information not required or redundant for you like gene ids, gene_type and strand information etc.**


step 1: \tHAVANA\tgene

Step 2: [.]\t[.|+|-]\t[.]

step 3: gene_id "ENSG\d*[.]\d*";\s*gene_type "protein_coding";

step 4: multipe tags and different format for tag: tags "[Aa-Zz_]*";

### Compare format of lines

chr1	HAVANA	gene	65419	71585	.	+	.	gene_id "ENSG00000186092.7"; gene_type "protein_coding"; gene_name "OR4F5"; level 2; hgnc_id "HGNC:14825"; havana_gene "OTTHUMG00000001094.4";

chr1	HAVANA	gene	1232237	1235041	.	+	.	gene_id "ENSG00000176022.7"; gene_type "protein_coding"; gene_name "B3GALT6"; level 2; hgnc_id "HGNC:17978"; tag "retrogene"; havana_gene "OTTHUMG00000001813.3";

chr1	HAVANA	gene	11806096	11848079	.	+	.	gene_id "ENSG00000011021.23"; gene_type "protein_coding"; gene_name "CLCN6"; level 2; hgnc_id "HGNC:2024"; tag "ncRNA_host"; tag "overlapping_locus"; havana_gene "OTTHUMG00000002299.8";

step 5: level \d;\shgnc_id\s"HGNC:\d*";\s*havana_gene\s"OTTHUMG\d*[.]\d*";

step 6: level \d;\s*havana_gene\s"OTTHUMG\d*[.]\d*";

step 7: Remove spaces at the end
\s*$



## **Excercise 4: Find genes from sex and mitochondrial chromosomes**

^chr[Y|M|X]

# Remove genes  that belong to sex and mitochondrial chromosomes
^chr[Y|M|X].*


## **Exercise 5: Remove and add "chr" prefix - One of the most common formatting thing in Bioinformatics!**

Magic symbol: ^

![Workshop2_Figure3](https://user-images.githubusercontent.com/19689717/223509196-311f1f8c-1925-4919-8ac5-b734d3493c28.png)

