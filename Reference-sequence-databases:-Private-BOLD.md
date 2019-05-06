This page describes the method for creating a blast database of private bold data.<br />
<br />
First of all, you need to download your sequences:
```
[image will be uploaded later]
```
Download the gbif backbone data, this is for adding the kingdom 
```
wget http://rs.gbif.org/datasets/backbone/backbone-current.zip
```
unzip
```
unzip -j backbone-current.zip "Taxon.tsv"
```
extract only the necessary columns
```
awk -F "\t" '{{print $18"\t"$19"\t"$20"\t"$21"\t"$22"\t"$23}}' Taxon.tsv > gbif_taxonomy.tsv
```