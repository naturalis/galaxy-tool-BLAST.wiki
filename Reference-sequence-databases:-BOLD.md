### Create a BOLD blast database with taxonomy<br />
**Download fasta files**<br />
The fasta files will be downloaded trough the api, every phylum has it's own fasta file. The files are placed in a folder called bold_fasta_files.
```
sh utilities/bold/get_bold_taxonomy.sh
```
**Check for errors**<br />
It can happen that the fasta file is not complete, using the following script is a way to check this. Edit or move the script so it checks the right folder.
```
utilities/bold/simplecheck_bold_sequences.sh
```

```
bold_fasta_files/Acanthocephala_sequences.fasta

bold_fasta_files/Acoelomorpha_sequences.fasta

bold_fasta_files/Annelida_sequences.fasta

bold_fasta_files/Arthropoda_sequences.fasta

Fatal error: Uncaught <table style="border: 1px" cellspacing="0">
<tr><td colspan="3" style="background: #ff9999"> <b>HTTP_Request2_MessageException</b>: Request timed out due to default_socket_timeout php.ini setting in <b>/usr/share/pear/HTTP/Request2/SocketWrapper.php</b> on line <b>167</b></td></tr>
<tr><td colspan="3" style="background-color: #aaaaaa; text-align: center; font-weight: bold;">Exception trace</td></tr>
<tr><td style="text-align: center; background: #cccccc; width:20px; font-weight: bold;">#</td><td style="text-align: center; background: #cccccc; font-weight: bold;">Function</td><td style="text-align: center; background: #cccccc; font-weight: bold;">Location</td></tr>
<tr><td style="text-align: center;">0</td><td>HTTP_Request2_SocketWrapper->checkTimeout()</td><td>/usr/share/pear/HTTP/Request2/SocketWrapper.php:167</td></tr>
<tr><td style="text-align: center;">1</td><td>HTTP_Request2_SocketWrapper->readLine(16384)</td><td>/usr/share/pear/HTTP/Request2/Adapter/Socket.php:992</td></tr>
<tr><td style="text- in /usr/share/pear/HTTP/Request2/SocketWrapper.php on line 257
<style type="text/css">
```