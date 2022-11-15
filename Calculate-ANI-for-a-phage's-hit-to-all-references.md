Use the python script titled: "1_get_inphared_ani.py"

Command:

`python 1_get_inphared_ani.py rd2_checkvbee_inphared_blast.txt rd2_checkvbee_orfs.fna /groups/Aylward_Lab/riley/caudo_inphared/caudo_inphared_genes.fna /groups/Aylward_Lab/riley/caudo_inphared/1Sep2021_inphared_family_tbl.txt beephage_inphared_ani.txt`


This command has positional arguments rather than labeled arguments - meaning that the order that you provide the command the elements (input file names, output names, etc) matters.

Here are the arguments in order:

1. The first input is the blast file (output from Step 1). Here called: rd2_checkvbee_inphared_blast.txt
2. The open reading frame sequences of your phages (Here called: rd2_checkvbee_orfs.fna)
3. The open reading frames of the reference phages (here called: caudo_inphared_genes.fna)
4. The table with the family designation of each reference sequence (Here called: 1Sep2021_inphared_family_tbl.txt)
5. The output file name (here called: beephage_inphared_ani.txt)