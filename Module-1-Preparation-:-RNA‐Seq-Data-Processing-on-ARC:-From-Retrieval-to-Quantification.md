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
mkdir raw_fastq_files
```
```
mkdir mapping 
```

### 5. Download in the main RNASeqWorkshop2026_Bundle folder 
wget https://github.com/ankita86/ACHRI/blob/main/Excercise_RNAWorkshop_Bundle/02_index_genome.slurm




