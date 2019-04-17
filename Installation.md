## This page is deprecated and will be modified later
## Prerequisites
For now BLAST 2.6.0 is beeing used. Version 2.7.1 contains a bug and is unable to retrieve taxonomy information for tabular output. To install BLAST the following commands are used.
```
cd /home/galaxy/Tools/
sudo wget ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.6.0/ncbi-blast-2.6.0+-x64-linux.tar.gz
sudo tar xvzf ncbi-blast-2.6.0+-x64-linux.tar.gz
sudo rm ncbi-blast-2.6.0+-x64-linux.tar.gz
sudo chmod 777 ncbi-blast-2.6.0+/bin/*
sudo ln -s /home/galaxy/Tools/ncbi-blast-2.6.0+/bin/blastn /usr/local/bin/blastn2.6.0
sudo ln -s /home/galaxy/Tools/ncbi-blast-2.6.0+/bin/makeblastdb /usr/local/bin/makeblastdb2.6.0
```
To make the blast databases, BLAST 2.8.0 will be used. 
```
cd /home/galaxy/Tools/
sudo wget ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.8.0alpha/ncbi-blast-2.8.0-alpha+-x64-linux.tar.gz
sudo tar xvzf ncbi-blast-2.8.0-alpha+-x64-linux.tar.gz
sudo rm ncbi-blast-2.8.0-alpha+-x64-linux.tar.gz
sudo chmod 777 ncbi-blast-2.8.0+/bin/*
sudo ln -s /home/galaxy/Tools/
sudo ln -s /home/galaxy/Tools/ncbi-blast-2.8.0+/bin/makeblastdb /usr/local/bin/makeblastdb2.8.0
```
## Adding to Naturalis galaxy
```
cd /home/galaxy/Tools
sudo git clone https://github.com/naturalis/galaxy-tool-BLAST
sudo chmod 777 galaxy-tool-BLAST/*
sudo ln -s /home/galaxy/Tools/galaxy-tool-BLAST/blastn_wrapper.py /usr/local/bin/blastn_wrapper.py
sudo ln -s /home/galaxy/Tools/galaxy-tool-BLAST/blastn_add_taxonomy.py /usr/local/bin/blastn_add_taxonomy.py
sudo ln -s /home/galaxy/Tools/galaxy-tool-BLAST/blastn.sh /home/galaxy/galaxy/tools/identify/blastn.sh
sudo ln -s /home/galaxy/Tools/galaxy-tool-BLAST/blastn.xml /home/galaxy/galaxy/tools/identify/blastn.xml
```
Add the following line to /home/galaxy/galaxy/config/tool_conf.xml
```
<tool file="identify/blastn.xml" />
```


