### Create UNITE blast database<br />
**Download UNITE fasta file**<br />
The download link can be changed check this https://unite.ut.ee/repository.php for the latest UNITE+INSDC database.\
Select the "all eukaryotes" repository (example below dd. 2021-02-12 is version 8.2). Make sure the filename\
corresponds to the link; occassionaly presumed .gz files turned out to be .tar.gz
```
wget https://files.plutof.ut.ee/public/orig/BF/49/BF49FBF4B47314A1CC5238B280FC58BFB8CEBD44A8D45F4A2BF5B8A466715693.gz

gunzip BF49FBF4B47314A1CC5238B280FC58BFB8CEBD44A8D45F4A2BF5B8A466715693.gz

mv BF49FBF4B47314A1CC5238B280FC58BFB8CEBD44A8D45F4A2BF5B8A466715693 input.fa
```
**Change header**<br />
```
sed 's/>/>UNITE|/g' input.fa | sed -i 's/ë/e/g' | sed -i 's/×/x/g' > UNITE.fa

```
**Make blast database**<br />
```
makeblastdb2.8.1 -in UNITE.fa -dbtype nucl
```
Normally the above command would be run as **_makeblastdb -in UNITE.fa -dbtype nucl_** but because of\
issues with v.2.9 we fell back on the previous version.