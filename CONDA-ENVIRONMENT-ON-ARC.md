
## How to Install Conda

Follow this tutorial - https://rcs.ucalgary.ca/Conda_on_ARC

During miniforge3 installation, change the path of the installation directory to -> /home/username/software/miniforge3, in this way there is not an issue with the following commands/steps mentioned  in the ARC tutorial - 

<img width="1304" height="259" alt="image" src="https://github.com/user-attachments/assets/3690a69d-062d-4019-a6bb-2d0cc98fb924" />
 


## After installing conda - create environment, activate and install software - 
```
conda create --name rnaseq_workshop

```

```
conda activate rnaseq_workshop

```

```
conda install -c conda-forge -c bioconda fastqc sra-tools=3.1 fastp star
```


## Activating conda on starting ARC - 

```
source ~/software/init-conda

```

You should see base like this -

<img width="1620" height="163" alt="image" src="https://github.com/user-attachments/assets/1b8bac4c-2a37-4151-ab78-7a1b7f2b491c" />


