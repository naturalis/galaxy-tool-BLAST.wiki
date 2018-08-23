To add the taxonomy to the blast results the scripts need a reference. Currently the taxonomy of BOLD, Genbank, GBIF and catalogue of life is being used. With the following commands references are downloaded, created and added to the server. Currently the taxonomy files are stored in /media/GalaxyData/blast_references/taxonomy.

### BOLD
```
bash utilities/get_bold_taxonomy.sh
python add_bold_taxonomy.py
mv bold_db /media/GalaxyData/blast_references/taxonomy 
```
### GBIF and Catalogue of life
```
wget http://rs.gbif.org/datasets/backbone/backbone-current.zip
unzip -j backbone-current.zip "Taxon.tsv"
wget [catalogueoflife taxonomy link]
unzip -j 2018-07-31-archive-complete.zip "taxa.txt"
python add_gbif_to_database.py
mv taxonomy_db2 /media/GalaxyData/blast_references/taxonomy
```
### Genbank
```
sudo wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/new_taxdump/new_taxdump.zip
unzip -j new_taxdump.zip "rankedlineage.dmp"
unzip -j new_taxdump.zip "merged.dmp"
mv rankedlineage.dmp /media/GalaxyData/blast_references/taxonomy
mv merged.dmp /media/GalaxyData/blast_references/taxonomy    
```
