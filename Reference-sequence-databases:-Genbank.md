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

## The section below deprecated but can still be useful to create a database manually
### Sub-selections<br />
Genbank is big and always growing (https://www.ncbi.nlm.nih.gov/genbank/statistics/). Because of the amount of sequences it takes long to blast against this reference. Most of the time not all the sequences are needed with identifying amplicon data. With the following commands you can make sub-selections of genbank.

**Download nt database**<br />
We use the fasta file because there can be sequences missing in the pre-formatted database, a discussion about this can be found here:https://www.biostars.org/p/341915/
```
wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nt.gz
gunzip nt.gz
```
**Create and download a taxonomy mapping file**
```
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz
gunzip nucl_gb.accession2taxid.gz
sed '1d' nucl_gb.accession2taxid | awk '{print $2" "$3}' > accession_taxonid
```
**Create sub-selections of the nt database** 
```
utilities/genbank/filter_nt.py
```
**Now the selections are made, the fasta files need to be indexed**
```
sudo makeblastdb2.8.0 -in CO1.fa -dbtype nucl -taxid_map accession_taxonid -parse_seqids
sudo makeblastdb2.8.0 -in 12S.fa -dbtype nucl -taxid_map accession_taxonid -parse_seqids
sudo makeblastdb2.8.0 -in ITS.fa -dbtype nucl -taxid_map accession_taxonid -parse_seqids
sudo makeblastdb2.8.0 -in matk.fa -dbtype nucl -taxid_map accession_taxonid -parse_seqids
sudo makeblastdb2.8.0 -in rbcl.fa -dbtype nucl -taxid_map accession_taxonid -parse_seqids
```
**Note: 16S selection**<br />
For some reason if the fasta file is rather large you can only make a blast database if the accession_taxonid file contains only the accessions of the fasta file that will be used to make a blast database. With the following command and script you can make a specific taxonid mapping file.
```
python utilities/genbank/get_taxon_list.py -f 16S.fa -m accession_taxonid -o 16S_taxonid.map
sudo makeblastdb2.8.0 -in 16S.fa -dbtype nucl -taxid_map 16S_taxonid.map -parse_seqids
```

### Bacterial genomes<br />
This will make a selection of complete or partial genome sequences. Marker genes can be present in bacteria but are not always annotated. This selection can help with detecting bacteria in samples.  
**Get taxidlineage file**
```
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/new_taxdump/new_taxdump.zip
unzip -j new_taxdump.zip "taxidlineage.dmp"
```
**Get accessions from bacterial sequences**
```
python utilities/genbank/get_accession_of_taxonid.py -t taxidlineage.dmp -i 2 -a nucl_gb.accession2taxid -o bacterial_accessions
```
**Make the sub-selection**
```
python utilities/genbank/bacterial_genome_selection.py -db nt -a bacterial_accessions -o bacterial_genome_selection.fa
```
**Make the taxonid mapping file and create the blast database**
```
python utilities/genbank/get_taxon_list.py -f bacterial_genome_selection.fa -m accession_taxonid -o bacterial_genome_selection_taxonid.map
sudo makeblastdb2.8.0 -in bacterial_genome_selection.fa -dbtype nucl -taxid_map bacterial_genome_selection_taxonid.map -parse_seqids
```
