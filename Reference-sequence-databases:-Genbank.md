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
When the snakemake pipeline is done there will be an output folder containing folders for each sub-selection. You can move the folders to a destination of choice. To use the blast database in galaxy the path of the database need to be added to the blastn.xml file. See the example below.
```
<macro name="local_databases">
    <param name="database" type="select" multiple="true" label="Database">
        <option value="/home/galaxy/Tools/galaxy-tool-BLAST/utilities/silva/output/SILVA/18S.fa" label="18S">18S Genbank</option>
    </param>
</macro>
```
This galaxy blast tool can add taxonomy information to the blast hits. For the genbank references the files merged.dmp and rankedlineage.dmp are needed. The files are being downloaded bij de snakefile and you can find them in the output/taxonomy folder.  
