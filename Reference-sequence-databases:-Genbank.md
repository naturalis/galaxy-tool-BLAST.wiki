### Pre-formatted blast database<br />
Downloading the full genbank database for BLAST
```
update_blastdb.pl nt_v5 --blastdb_version 5 --passive
for i in *.gz; do tar -xzvf $i; rm $i; done
```
### Sub-selections<br />
Genbank is big and always growing (https://www.ncbi.nlm.nih.gov/genbank/statistics/). Because of the amount of sequences it takes long to blast against this reference. Most of the time not all the sequences are needed with identifying amplicon data. With the snakefile (utilities/genbank/Snakefile) you can create the sub-selections.
<br />
First create a conda environment
```
conda env create -f utilities/environment.yml
```
Go to the utilities folder of genbank
```
cd galaxy-tool-BLAST/utilities/genbank
```
Activate the environment
```
conda activate snakemake37
```
To create the databases execute the snakefile
```
snakemake -j 6
```
