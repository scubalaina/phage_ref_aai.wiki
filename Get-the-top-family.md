Once you have the table from step 3, you can decide how to use that information to decide which family a phage belongs.
The script below simply reports the reference and family that a phage shared the most genes with.
However, you could modify the script to assign the phage the family with the most genomes it hit to. Or the best ANI, etc.

Here is the command to get the info of the phage with the most proteins to a reference:

`python 3_get_maxprot_genfam.py rd2_checkvbee_inphared_ani.tsv > rd2_checkv_bee_topref_info.tsv`

Again, this script uses positional arguments.

* rd2_checkvbee_inphared_ani.tsv = the input file (don't need the family statistics file for this)
* rd2_checkv_bee_topref_info.tsv = the output file, the ">" pipes the output from the script into this file.