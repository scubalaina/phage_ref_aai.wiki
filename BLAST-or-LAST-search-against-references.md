## **First, make your reference database.**

Example command:
`makeblastdb -in caudo_inphared_orfs_nucl.fna -dbtype nucl -out caudo_inphared_genes_blastdb -parse_seqids `

* in = the fasta file with the reference open reading frames (ORFs, nucleotide sequences of genes)
* dbtype = sequence type (prot if using amino acid sequences) nucl = nucleotide
* out = name of output database
* parse_seqids = not really sure but i think it keeps track of sequence IDs when the database is made and doesn't create new IDs


## **Then, run the blast search.**

Example command:

`blastn -query rd2_checkvbee_orfs.fna -out rd2_checkvbee_inphared_blast.txt -db /groups/Aylward_Lab/riley/caudo_inphared/caudo_inphared_genes_blastdb -evalue 0.001 -outfmt 6`

* query = input open reading frames (ORFs, nucleotide sequences of genes) encoded by your phages
* out = name of output file
* db = the blast database (or last database) of the reference ORFs 
* evalue = evalue cutoff (we used 0.001 here)
* outfmt = output format (we used 6 here because it makes the output a tab-separated table. it has no headers, but those can be found [here](https://www.metagenomics.wiki/tools/blast/blastn-output-format-6).