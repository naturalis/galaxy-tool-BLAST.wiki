### Create UNITE blast database<br />
**Download UNITE fasta file**<br />
The download link can be changed check this https://unite.ut.ee/repository.php for the latest UNITE+INSDC database.
Make sure to select the "all eukaryotes" repository (example below dd. 2021-02-04 is dated 2020-02-04)
```
wget https://files.plutof.ut.ee/public/orig/85/30/853011150A25C68BC48CEBB4D6E389834AB0CA5D27099853274ADFB347D842AB.gz
gunzip 853011150A25C68BC48CEBB4D6E389834AB0CA5D27099853274ADFB347D842AB.gz 
```
**Change header**<br />
```
sed 's/>/>UNITE|/g' 853011150A25C68BC48CEBB4D6E389834AB0CA5D27099853274ADFB347D842AB > UNITE.fa
sed -i 's/ë/e/g' UNITE.fa
sed -i 's/×/x/g' UNITE.fa
```
**Make blast database**<br />
```
makeblastdb -in UNITE.fa -dbtype nucl
```
The latter is currently run as `makeblastdb2.8.1 -in UNITE.fa -dbtype nucl` because of issues with v.2.9