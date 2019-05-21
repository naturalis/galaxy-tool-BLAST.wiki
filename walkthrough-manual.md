This documentation page takes you by the hand and walks with you through the code from input to output. Reading this documentation can help you to easier find bugs or make adjustments. The reason that blastn is "wrapped" is because this repo is specially made for the use in galaxy.  

### Blasting with blastn_wrapper.py<br />

It all starts with executing blastn_wrapper.py
```
blastn_wrapper.py -i [input] -it [input type] -of [output folder] -bt [blast task] -bm [max_target_seqs] -dbt [blast database type] -db [database] -id [identity treshold] -cov [coverage treshold] -outfmt [output format]
```
** Parameter explanation: **

| param | Description |
| --- | --- |
| -i [input] | Input file in fasta format or a zip file containing fasta files |
| -it [input type] | fasta or zip |
| -of [output folder] | name of the folder to store the output and temp files, automatically created |
| -bt [blast task] | blastn or megablast |
| -bm [max_target_seqs] | maximum number hits to write to the output (-max_target_seqs or -num_alignments)  |
| -dbt [blast database type] | user input or locally already present on the Naturalis galaxy server |
| -db [database] | path to the blast database |
| -id [identity treshold] | identity treshold for blast (-perc_identity) |
| -cov [coverage treshold] | coverage treshold |
| -outfmt [output format] | blast outfmt format, ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11','custom_taxonomy'] |


More to come... 