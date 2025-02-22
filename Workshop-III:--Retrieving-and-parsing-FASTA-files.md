In this workshop, we will be focusing on –

1. Retrieving and parsing FASTA files.
2. We will work on other examples of routine data parsing exercises. For example, select/deselect identifiers containing some specific symbol, duplicate lines, comparing files.
3. Explore web-based utilities for *small* FASTA files.

## **Retrieving and parsing FASTA files:**

Download fasta file from GENCODE:

[Protein-coding transcript translation sequences](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_43/gencode.v43.pc_translations.fa.gz)

**Exercise 1: Extract headers/identifiers of the FASTA file**

* Hint: Use bookmark feature 

_Patience is the key 😮‍💨_


Note: Download list of FASTA identifiers if your notepad++ is taking too long -  [Fasta identifiers](https://github.com/ankita86/ACHRI/blob/main/fasta_identifiers.txt)


### **Learning capture groups and backreferences functionality of Notepad++ by an example and implementing it for exercise 2 and 3**
This is a great utility when you want to capture a pattern buried inside the text and want to get rid of non-required information. Using this functionality, constructing patterns become easier and shorter. Idea is to subset the pattern or capture group in parenthesis i.e. () - whatever inside the parenthesis is what you want to keep and then use backreference to retrieve it.


More information: https://npp-user-manual.org/docs/searching/ [Section: Capture Groups and Backreferences]


Example - Extract only student's name and amount, exclude any other information:

Paste these two lines in Notepad++ -

``Jack has $100 in his school bag``

``Jill has $200 in his college bagpack``

* Solution: Find regular expression - `has\s([$]\d*).*` and replace by \1 as shown in two snapshots -

**Find**

![backreference_1](https://user-images.githubusercontent.com/19689717/224183507-343b11fb-ac51-4109-ac0d-fdc33c043fd0.PNG)

**Replace**

![backreference_2](https://user-images.githubusercontent.com/19689717/224183333-db57b3e0-3aa3-44ff-9603-fa5344541d84.PNG)


**Exercise 2: Simplify headers - for example, keep only Ensembl protein ID and gene name**

(a). Extracting only protein IDs -
* Solution: Find `[|]ENST.*` and replace by nothing.

(b). Extracting only transcript IDs -
* Solution: 
`>ENSP.*[|](ENST\d*[.]\d*).*`
  replace by \1


**Exercise 3: Retrieving protein ID length and then calculating length of longest and shortest transcript**

(a). Extracting protein IDs and length -
* Solution: 

`[|]ENST.*([|]\d*)`
replace by \1

(b). Extracting protein IDs, gene name and length
* Solution:

`[|]ENST.*([|].*[|]\d*)`
replace by
\1


**Understanding limitations of notepad++ if we want to perform complex operations -**
Extracting FASTA sequences by mapping IDs.


## **Web-based resources to perform different operations on small FASTA file(s):**

[FaBox](https://users-birc.au.dk/~palle/php/fabox/index.php)

Examples -
1. Split headers
2. Merge fasta files
3. Extracting sequences by mapping identifiers



## **Routine data wrangling exercises in Bioinformatics:**

Download this file to perform following operations - 

[Sample_identifiers](https://github.com/ankita86/ACHRI/blob/main/fasta_identifiers.txt)

**1. Create a comma separated identifiers from a list separated by new lines :**

From -
Sample3_104i.txt

Sample4_0005.txt

Sample4_0005.txt

to

Sample3_104i.txt,Sample4_0005.txt ,Sample4_0005.txt

* Solution: Find \n and replace by ,


**2. Find and remove identifiers containing alphabet with numeric code -**

Sample3_**104i**.txt

Sample4_0005.txt

Sample4_0005.txt

* Solution: Find `**Sample\d+_\d*[A-Za-z].txt`** and replace by nothing.

**3. Remove duplicate identifiers-**

(* Hint: Notepad++ --> Edit --> Line operations --> Remove duplicate lines)

Sample4_0005.txt

Sample4_0005.txt


**4. Comparing two files using **Notepad++ plugin feature**-**

To compare open two files side-by-side -
![compare](https://user-images.githubusercontent.com/19689717/224182465-4e18c9bb-5bc8-4011-85ce-060ae30c378f.png)

