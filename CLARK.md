# CLARK

## Installation

    wget http://clark.cs.ucr.edu/Download/CLARKV1.2.5.tar.gz
    tar -xzvf CLARKV1.2.5.tar.gz
    cd CLARKSCV1.2.5
    ./install.sh

## Database Preparation
Create folder for custom database

`mkdir -p DIR_DB/Custom`

Copy the reference files into the database folder

`cp ${path_to_reference}/*.fasta DIR_DB/Custom`

Manually create taxonomic id to file mapping. This is normally done automatically by the tool from NCBI sequence ids. However, we directly determined taxonomic ids (without saving NCBI taxonomic ids), therefore this "hack" needs to be done.

To skip the accession lookup step, lines **129-132** in `make_metadata.sh` file need to be commented out. **This ugly hack will be fixed if CLARK proves to be a useful tool.**

`paste <(ls DIR_DB/Custom/*.fasta) <(grep -P "CR_[0-9]+_Contig_0" refGenomeTaxMapping.tsv | sort | cut -f1,2) > DIR_DB/.custom.fileToAccssnTaxID`

Create the custom dabase

`./set_targets.sh DIR_DB custom`