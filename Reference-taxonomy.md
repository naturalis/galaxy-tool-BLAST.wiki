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
wget http://www.catalogueoflife.org/DCA_Export/zip-fixed/2020-01-10-archive-complete.zip
unzip -j 2020-01-10-archive-complete.zip "taxa.txt"
python add_gbif_to_database.py
<!--- mv taxonomy_db2 /media/GalaxyData/blast_references/taxonomy -->
mv taxonomy_db2 /extend/blast_databases/taxonomy
```
### Genbank
```
sudo wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/new_taxdump/new_taxdump.zip
unzip -j new_taxdump.zip "rankedlineage.dmp"
unzip -j new_taxdump.zip "merged.dmp"
mv rankedlineage.dmp /extend/blast_databases/taxonomy
mv merged.dmp /extend/blast_databases/taxonomy    
```

Reference taxonomy for the Genbank [subselections](https://github.com/naturalis/galaxy-tool-BLAST/wiki/Reference-sequence-databases:-Genbank#sub-selections) is also downloaded with the [Snakefile](https://github.com/naturalis/galaxy-tool-BLAST/blob/master/utilities/genbank/Snakefile). Because the Blast wrapper uses the same taxonomy files (/media/GalaxyData/blast_references/taxonomy/*.dmp) for nt complete as for the subselections, these files should be identical. For now, creating the subsets right after downloading the pre-formatted BLAST nt database will be sufficient.  
Future implementations could either add nt complete to the Snakefile (slow) or feed the dowloaded files from nt complete (nt.gz has to be downloaded simultaneouly) to the Snakefile.