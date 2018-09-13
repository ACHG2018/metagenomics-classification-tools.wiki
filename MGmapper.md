## Installation

To run MGmapper on a personal computer, KyotoCabinet needs to be installed as a tool to retrieve data from database.

First the package can be downloaded using following command:

`git clone https://bitbucket.org/genomicepidemiology/mgmapper.git`

After downloading the file, MGmapper.init needs to be set up properly

The content of the initiation file is listed below:

    export MGmap_HOME=/Users/juichanglu/AcademicProject/AHG/mgmapper
    export MGmap_MAIN_DB=/Users/juichanglu/AcademicProject/AHG/mgmapper/db
    export MGmap_PYTHON=/Users/juichanglu/anaconda3/envs/py27/bin/python
    export MGmap_BWA=/usr/local/bin/bwa
    export MGmap_SAMTOOLS=/Users/juichanglu/anaconda3/envs/py27/bin/samtools
    export MGmap_BEDTOOLS=/Users/juichanglu/anaconda3/envs/py27/bin/bedtools
    export MGmap_PIGZ=/Users/juichanglu/anaconda3/envs/py27/bin/pigz
    export MGmap_CUTADAPT=/Users/juichanglu/anaconda3/envs/py27/bin/cutadapt
    export MGmap_MAKEBLASTDB=/Users/juichanglu/anaconda3/envs/py27/bin/makeblastdb
    export MGmap_BLASTDBCMD=/Users/juichanglu/anaconda3/envs/py27/bin/blastdbcmd

After editing the file to point to the correct binary on your personal computer run the followin command:

`source MGmapper.init`

Following initiation, we can now download the official database for testing:

`./MGmapper_makedb.pl -d 0,1 -r unix`

The command will download bacteria and virus database on unix system. On a personal computer, it is not realistic to download the database. The bacteria database alone exceeds 400GB.

Current issue is to resolve database issue so I can test the tool with our database.

I have tried to construct the database using the following command:

`samtools faidx AHG_REF`

`bwa index AHG_REF`

`../scripts/tax.pl -t taxid`

I'm still working on downloading tax id file from NCBI. Once resolved, the following command can be executed:

`../scripts/tax.pl -i REF_AHG.inp -p ../databases/mirror/taxonomy -t taxid -o AHG_REF.tax`

The database directory should include the following files:

    AHG_REF.fai
    AHG_REF.sa
    AHG_REF.pac
    AHG_REF.ann
    AHG_REF.bwt
    AHG_REF.tax
    AHG_REF.kch

Currently the issue is that the tool can not correctly locate the database and use it for alignment.