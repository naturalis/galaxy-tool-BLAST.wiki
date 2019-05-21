This documentation page takes you by the hand and walks with you through the code from input to output. Reading this documentation can help you to easier find bugs or make adjustments. The reason that blastn is "wrapped" is because this repo is specially made for the use in galaxy.  

### Blasting with blastn_wrapper.py<br />

It all starts with executing blastn_wrapper.py
```
blastn_wrapper.py -i [input] -it [input type] -of [output folder] -bt [blast task] -bm [max_target_seqs] -dbt [blast database type] -db [database] -id [identity treshold] -cov [coverage treshold] -outfmt [output format]
```
Parameter explanation:

| param | Description |
| --- | --- |
| -i [input] | List all new or modified files |
| -it [input type] | Show file differences that haven't been staged |

More to come... 