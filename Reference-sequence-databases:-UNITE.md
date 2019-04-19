### Create UNITE blast database<br />
**Download UNITE fasta file**<br />
```
wget https://files.plutof.ut.ee/doi/A1/C9/A1C964DFB03C2A1B37FA16784BA739C88F0941AC68560CEA54DD707F1CF00AC4.zip
unzip A1C964DFB03C2A1B37FA16784BA739C88F0941AC68560CEA54DD707F1CF00AC4.zip
```
**Change header**<br />
```
sed 's/>/>UNITE|/g' sh_general_release_dynamic_s_10.10.20.fasta > UNITE.fa
sed -i 's/ë/e/g' UNITE.fa
```
**Make blast database**<br />
```
sudo makeblastdb -in UNITE.fa -dbtype nucl
```