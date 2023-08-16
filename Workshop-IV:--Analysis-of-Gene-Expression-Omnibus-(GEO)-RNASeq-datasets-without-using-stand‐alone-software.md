
### **GEO : Dataset, questions and analysis**

# **[GEO](https://www.ncbi.nlm.nih.gov/geo/)**


## **Dataset and questions**

**Dataset 1**: Kyrousi C, O'Neill AC, Brazovskaja A, He Z et al. Extracellular _LGALS3BP_ regulates neural progenitor position and relates to human cortical complexity. Nat Commun 2021 Nov 2;12(1):6298. PMID: [34728600](https://www.ncbi.nlm.nih.gov/pubmed/34728600)


**Brief overview:** Genes that are either human-specific or have a human-enriched expression pattern are essential to understand the evolution and development of the human cortex. The authors of this study focused on establishing the role of the gene _LGALS3BP_ (a well-known cancer biomarker) in understanding human corticogenesis. The aim of this study is – “To decipher the molecular mechanisms through which _LGALS3BP_ modulates human neurogenesis, human neural progenitors (NPC) distribution, and gyrification”. 


**Bulk RNASeq dataset:** Stage-specific bulk RNASeq of cerebral organoids (in addition to other datasets like scRNA, proteome). This study analysed RNASeq longitudinal expression of _LGALS3BP_. 


![image](https://github.com/ankita86/ACHRI/assets/19689717/0c2fd8df-bcda-4a5a-9889-4c4dba823cbc)




# **Objectives of this workshop:**

1.	Find differentially expressed genes between different stages of wild-type cerebral organoids (7 stages: 17, 23, 40, 70, 120, 140 and 158 days).
2.	To examine the longitudinal expression of other human-specific or differentially expressed genes implicated in the cortical development.

### **Premise of objective 2:**

"These data suggest that LGALS3BP may be one of the earliest genes regulating apical to basal NPC specification, placing it as a key player in the evolution of the human cerebral cortex. A few other genes have recently been described as key players: the primate-specific isoform of PLEKHG6, which regulates the number of apical versus basal NPCs, the NOTCH2NL paralogues which are a newly identified hominid-specific group of duplicated genes shown to promote the expansion of cortical progenitors in humans19, ARHGAP11B, a human-specific duplicated gene, HOPX a bRG-specific gene promoting NPCs amplification and bRG generation in mice, TMEM14B a primate-specific gene promoting cortical expansion and folding by marking bRGs, and Trnp1 a gene highly expressed in mice and which must be downregulated to regulate cerebral cortex expansion in gyrencephalic species. Our work, together with previous studies, suggests that genes which are either humans pecific or have a human-enriched expression pattern are essential for the evolution of gyrified species and the human cortex during development."



   [Download excel for objective 2](https://github.com/ankita86/ACHRI/blob/main/Sample_TPM_genes_workshopIV.xlsx)

### **Data - (GSE181405):** [GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE181405)


### **Analysis methods:**

## **NCBI's GEO2R utility**

* It is a web-based tool to perform differential expression analysis of RNASeq and microarray datasets. 
  
* Manual: Usage and limitations - [GEO2R](https://www.ncbi.nlm.nih.gov/geo/info/geo2r.html#vooma)

* Video: [Tutorial video](https://www.youtube.com/watch?v=9RyWjzSnaE0&t=2s)

* [Tutorial - NCBI-generated RNA-seq count data](https://www.ncbi.nlm.nih.gov/geo/info/rnaseqcounts.html?utm_source=ncbi_insights&utm_medium=referral&utm_campaign=geo-human-rna-seq-20230419) (This tutorial has details about processing pipeline used by NCBI to generate RNA-Seq count data). 

As on Aug 15, 2023 - 

**"Why NCBI generates RNA-seq count data**

**A major barrier to fully exploiting and reanalyzing the massive volumes of public RNA-seq data archived by SRA is the cost and effort required to consistently process raw RNA-seq reads into concise formats that summarize the expression results. To help address this need, the NCBI SRA and GEO teams have built a pipeline that precomputes RNA-seq gene expression counts and delivers them as count matrices that may be incorporated into commonly used differential expression analysis and visualization software."**


![image](https://user-images.githubusercontent.com/19689717/234934248-75f294bd-b3d8-4176-83e9-26dbee8d04dc.png)

****