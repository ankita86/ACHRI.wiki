# Preparation for Module 1 - 

### 1. Manage some space in you ARC home directory for the Workshop (~100 Gb)

### 2. Preferred Workshop folder name and structure - 


<img width="294" height="192" alt="image" src="https://github.com/user-attachments/assets/9aa32c73-79b4-422a-bca8-9db157cc372f" />


### 3. Run following commands in your home directory in the same order - 


```
mkdir RNASeqWorkshop2026_Bundle
```

```
cd ~/RNASeqWorkshop2026_Bundle/`
```

```
mkdir genome
```

```
cd genome
```

### 4. Download following in the genome directory and unzip files - 

[Link to download genome files](url)


```
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.40_GRCh38.p14/GCF_000001405.40_GRCh38.p14_genomic.fna.gz
```
```
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.40_GRCh38.p14/GCF_000001405.40_GRCh38.p14_genomic.gtf.gz
```
```
gunzip *.gz`
```

### 4. Create directories for storing raw and mapped files, intermediate and required counts file -

```
cd ..
```

```
mkdir mapping_sample
```

```
mkdir counts_sample
```


ARC to  ARC data transfer - 

### To transfer folder/files to ARC folder, use - Globus Web Application

To initiate data transfers using the Globus Web Application

Navigate to https://app.globus.org/ and log into with your UCalgary account.
Download link will be emailed 

Transfer all folders (use "select all" option) to the directory named "downloaded" inside RNASeqWorkshop2026_Bundle directory

<img width="998" height="845" alt="image" src="https://github.com/user-attachments/assets/5d50c4f5-bc9a-4285-b68f-c6aff9257bcf" />


