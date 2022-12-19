**Workshop I:**

**Objective - Retrieving and modifying fields, and subsetting the gene annotation file**

Instructions -
We can download gene annotation files from any resource like NCBI, Ensembl, GENCODE and so on. I will be using the following file from-
[Gene Annotation ](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_42/gencode.v42.annotation.gtf.gz)

This file has two extensions –
Gtf (General Transfer Format): This is one of the commonly used file formats to store gene annotation information, it is a tab separated text file with gtf extension.

More about the GTF file: [GTF](https://uswest.ensembl.org/info/website/upload/gff.html)

Gz - This is a zipped file format; you need to unzip it to extract the contents.

You can use GUI based applications to unzip gz files. For example - 

1.	If you are using windows, you can use either 7zip (https://www.7-zip.org/download.html) 
OR
WinZip utility to unzip gz files.

2.	Mac users can check this link: https://setapp.com/how-to/open-tar-gz-file

3.	Open in the text editor. For example,  Notepad++, Atom.

Before we start working on GTF file, we need to practice following small exercises to make yourself acquainted with the concept of regex -

**Practice exercise 1 - Regex**

Note: This exercise was tested on Notepad++ for the Workshop

"In 2016, Mark Ziemann and his colleagues at the Baker IDI Heart and Diabetes Institute in Melbourne, Australia, quantified the problem. They found that one-fifth of papers in top genomics journals contained gene-name conversion errors in Excel spreadsheets published as supplementary data [2]. These data sets are frequently accessed and used by other geneticists, so errors can be perpetuated and distort further analyses."

Use regex and find the following in the above text -

* Highlight spaces and tab 
* Find the word “the” and replace it wit “OH”. [Hint: Using word boundary \b]
* Find digits - \d
* Find year -\d{4}


**Practice exercise 2:**
To understand how widely used Wildcard character works : **., ?, * [], !,** -
Questions -
1. Find all words that start with the letter "b" and ends with letters "ll" ( **Answer: b.*ll** )
2. Find all words that with the letter "b" and ends with letters "ll" but have either letter "a" or "e" in between ( **Answer: b[a|e]ll** )
3. Find all words that with the letter "b" and ends with letters "ll" but a single alphabet or letter is allowed between "b" and "ll" ( **Answer: b.?l** )


ball
bell
bill
bacll


**Moving to the main exercise - Extracting/Retrieving and modifying fields, and subset Gene annotation file**

1. Make separators visible in the gene annotation file - Tab, spaces, line feed [Hint: Show all characters icon in Notepad++]
![test](https://user-images.githubusercontent.com/19689717/208480403-984abe5c-ab4e-4b7b-b819-e225d8593d47.png)


2. Remove lines that starts with symbol "#" in the annotation file. Lines starting with "#" describes data  or comment lines. [Hint: CTRL+F --> go to mark --> type symbol --> select Bookmark line option --> you'll see blue dots in front of lines that are bookmarked--> select Bookmark option in the search bar (Main menu) --> Remove Bookmarked lines
Step1: ![test_2](https://user-images.githubusercontent.com/19689717/208481463-144d681b-76e8-4ad2-a941-4012bb100511.PNG)
Step2: 
![bookmark](https://user-images.githubusercontent.com/19689717/208483694-93d0ac09-754a-408e-a5dd-1b62cfe0cca0.png)


In Workshop II, we would be practicing more exercises on the gene annotation file.
