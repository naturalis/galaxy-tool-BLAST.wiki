### Creating the reference database for GBIF
Download the taxonomy backbone
```
wget http://rs.gbif.org/datasets/backbone/backbone-current.zip
```
unzip
```
unzip backbone-current.zip
```
Create the database (currently the path to Taxon.tsv is hard coded)
```
python3 utilities/gbif/make_gbif_database.py
```
NOTE: This is the same database as the taxonmatcher tool