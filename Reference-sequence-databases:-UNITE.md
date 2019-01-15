### Create UNITE blast database<br />
**Download UNITE fasta file**<br />
```
https://unite.ut.ee/sh_files/sh_general_release_10.10.2017.zip
unzip sh_general_release_10.10.2017.zip
```
**Change header**<br />
```
sed 's/>/>UNITE|/g' sh_general_release_dynamic_s_10.10.20.fasta > UNITE.fa
```
**Make blast database**<br />
```
sudo makeblastdb2.8.0 -in UNITE.fa -dbtype nucl
```