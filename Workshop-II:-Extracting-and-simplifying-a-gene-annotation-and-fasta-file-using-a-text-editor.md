Continued from workshop I....

Objectives - 
1. Extract only “gene” feature – MULTIPLE WAYS TO DO SAME TASK :\b, \t
2. Subset only protein coding genes
3. Remove and add “chr” prefix from file. Implications of substitute
4. Removing Havana transcript IDs and other redundant information
5. Check for duplicate lines

Understanding limitations of a text editor. 



**Extract only “gene” feature from the annotation file – MULTIPLE WAYS TO DO SAME TASK :\b, \t**


Note: Memory intensive step, so your computer might hang. Try copy bookmarked lines instead of removing bookmarked lines.
Observe number of fields are different in each line. Even the row numbers are much lesser than complete file, still it is difficult to process using excel.

2. Extract lines with protein coding genes.
(a) Use: Bookmark and remove unmarked lines
(b) Count number of lines


3. Remove and add "chr" prefix - One of the most common formatting thing in Bioinformatics!
Magic symbol: ^


4.  
