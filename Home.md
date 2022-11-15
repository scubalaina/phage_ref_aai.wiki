Welcome to the phage_ref_ani wiki!

Here's an overview of the steps.

1. BLASTn or LASTn the open reading frames of your sequences against a reference database of phages with known taxonomic assignment.

Instructions [here](https://github.com/scubalaina/phage_ref_aai/wiki/BLAST-or-LAST-search-against-references).

2. Calcuate the ANI between each phage and the references it hits to

Instructions [here](https://github.com/scubalaina/phage_ref_aai/wiki/Calculate-ANI-for-a-phage's-hit-to-all-references).

3. Get the maximum ANI of a phage to a member of each family it hit to. For example, if phageA hit to 10 Autographiviridae, the reference it hit to best would be reported (in addition to the number of references in that family that it shared a gene with - 10 here)

Instructions [here](https://github.com/scubalaina/phage_ref_aai/wiki/Calculate-maximum-ANI-for-each-family-a-phage-hits).

4. Get the top family of a phage (with different criteria (e.g. most shared genes, highest AAI)).

Instructions [here](https://github.com/scubalaina/phage_ref_aai/wiki/Get-the-top-family).