### Genbank
Genbank is big and always growing (https://www.ncbi.nlm.nih.gov/genbank/statistics/). Because of the amount of sequences it takes long to blast against this reference. A lot of times not all the sequences are needed. With the following commands you can make sub-selections of genbank.
**Download nt database**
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
utilities/filter_nt.py
```
**Now the selections are made, the fasta files need be indexed**
```
sudo makeblastdb2.6.0 -in CO1.fa -dbtype nucl -taxid_map accession_taxonid -parse_seqids
sudo makeblastdb2.6.0 -in 12S.fa -dbtype nucl -taxid_map accession_taxonid -parse_seqids
sudo makeblastdb2.6.0 -in ITS.fa -dbtype nucl -taxid_map accession_taxonid -parse_seqids
sudo makeblastdb2.6.0 -in 16S.fa -dbtype nucl -taxid_map accession_taxonid -parse_seqids
```
