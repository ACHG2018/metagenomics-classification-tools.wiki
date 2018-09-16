# CLARK

This page contains instructions for installation and run of CLARK. Scroll down to see the [result with the test input](https://github.com/ACHG2018/metagenomics-classification-tools/wiki/CLARK#results).

## Installation
```bash
wget http://clark.cs.ucr.edu/Download/CLARKV1.2.5.tar.gz
tar -xzvf CLARKV1.2.5.tar.gz
cd CLARKSCV1.2.5
./install.sh
```
## Database Preparation
Create a folder for custom database

`mkdir -p DIR_DB/Custom`

Copy the reference files into the database folder

`cp ${path_to_reference}/*.fasta DIR_DB/Custom`

Manually create taxonomic id to file mapping. This is normally done automatically by the tool from NCBI sequence ids. However, we directly determined taxonomic ids (without saving NCBI taxonomic ids), therefore this "hack" needs to be done.

```bash
paste <(ls DIR_DB/Custom/*.fasta) <(grep -P "CR_[0-9]+_Contig_0" refGenomeTaxMapping.tsv | sort | cut -f1,2) > DIR_DB/.custom.fileToAccssnTaxID
```

Create the custom dabase

`./set_targets.sh DIR_DB custom`

## Run 

`./classify_metagenome.sh -P Hello_World_R1.fa Hello_World_R2.fa -R test_results.txt --light`

* _-P_ option stands for paired end input
* _--light_ Is necessary for runs on a local machine, without this option, program fails with an allocation error on machines with insuficcient RAM

## Result Analysis 

The result of the `/classify_metagenome.sh` is a raw file which needs to be further processed.

`./estimate_abundance.sh -F test_results.txt.csv -D DIR_DB > test_abundance.txt`

# Results

* The raw result file [test_results.txt](https://github.com/ACHG2018/metagenomics-classification-tools/blob/master/CLARK/test_output/test_results.txt.csv) as well as abundance estimation file [test_abundance.txt](https://github.com/ACHG2018/metagenomics-classification-tools/blob/master/CLARK/test_output/test_abundance.txt) are in the folder [CLARK/test_output](https://github.com/ACHG2018/metagenomics-classification-tools/tree/master/CLARK/test_output).
   * These are the results for the test `hello_world.fasta` files.

* The drawback of this tool is that it assigns reads to taxonomic IDs and does not distinguish between different files in the reference database (with reference for the same species, possibly a different strain). 

* One solution is to run CLARK to classify reads into species
   * Further processing can be done to distinguish between different reference files of the same species.

* Or use fake tax id unique for each reference genome.
   * Is the taxonomy information used during the classification?

## Performance

* This result is based on the _ARGOS_Reference_Genome_Quantification.xlxs_ result file for the `hello_world.fasta`  test reads.

* Reference `CR_471`, belonging to _Francisella tularensis_ should account for **0.3313333333** of the test sample.
   * Abundance estimated by CLARK for _Francisella tularensis_ is **0.33333**, **1000** reads

* Reference `CR_496`, belonging to _Staphylococcus aureus_ should account for **0.3266666667** of the test sample.
   * Abundance estimated by CLARK for _Staphylococcus aureus_ is **0.3333**, **999** reads.

* The remaining species identified by CLARK is _Zika virus_ -- **0.33333** abundance, **1000** reads.
   * `Zika virus` accounts for the rest of the results in the quantification output file. However, it is split between different CR references, this shows the mentioned shortcoming of the CLARK classification.

* 1 (0.0003%) read was not classified by CLARK.

# Run With Unique Taxonomy IDs

First, delete the existing database indices
```bash
./resetCustomDB.sh
```

Create a new taxonomic id file with a unique id for each database entry.

```bash
paste <(ls DIR_DB/Custom/*.fasta | sort -V) <(grep -P "CR_[0-9]+_Contig_0" refGenomeTaxMapping.tsv | sort -V | cut -f1) <(ls DIR_DB/Custom/*.fasta | sort -V | cut -f 3 -d_ | cut -f1 -d.) > DIR_DB/.custom.fileToAccssnTaxID
```

Also create custom hierarchy file, there is no point to build it for arbitrary tax IDs.

```bash
yes "UNKNOWN" | head -n $(wc -l DIR_DB/.custom.fileToAccssnTaxID | cut -f1 -d" ") > unknown
paste <(cut -f1,3 DIR_DB/.custom.fileToAccssnTaxID) <(cut -f3 DIR_DB/.custom.fileToAccssnTaxID) unknown unknown unknown unknown > DIR_DB/.custom.fileToTaxIDs
rm unknown
```

Create an updated custom database

```bash
./set_targets.sh DIR_DB custom
```

Clark Run

```bash
./classify_metagenome.sh -P Hello_World_R1.fa Hello_World_R2.fa -R unique_results.txt --light
```

Process the raw result. The built in `estimate_abundance.sh` script cannot be used because we are using arbitrary taxonomic ids.

```bash
tail -n+2 unique_results.txt.csv | cut -f3 -d, | sort | uniq -c  | sort -k1,1nr | tr -s " " | tr " " "\t"  | cut -f2- > cnts.tsv
grep -P "CR_[0-9]+_Contig_0" refGenomeTaxMapping.tsv | cut -f2,4 -d_ | cut -f 1,3 | sed "s/_0//" > taxMapping
join -1 2 -2 1 <(sort -k2,2 cnts.tsv) <(sort -k1,1 taxMapping) | sort -k2,2nr | awk 'BEGIN{print "Count Reference Species"} {a=$2; $2=$1; $1=a; print}' | sed "s/\ /\t/" | sed "s/\ /\t/" > unique_abundance.tsv
```

## Result Analysis

* The raw (per read) result can be found in the file [unique_results.txt.csv](https://github.com/ACHG2018/metagenomics-classification-tools/blob/master/CLARK/test_output/unique_results.txt.csv), the processed result with counts per reference is saved in the [unique_abundance.tsv](https://github.com/ACHG2018/metagenomics-classification-tools/blob/master/CLARK/test_output/unique_abundance.tsv) file.

* It can be seen from the results that CLARK is hitting the right species but not really the right reference file. For example, _Staphylococcus aureus_ should be mapped to a single reference file but it is assigned to 56 different ones.

# Proposed Wokflow

Based on the results (finding correct species but not the specific reference file), I propose the following pipeline:

1. Use CLARK to assign reads to species.
2. _De novo_ assemble these reads into contigs
3. BLAST the contigs against reference files of the same species

# Run For all Samples

To run all samples on `gpuvannberg` server, following commands were executed:

Rename inputs so they end end with `.fastq`
```bash
cd /data2/users/tbruna3/inputs
seq -w 10 | xargs -I {} bash -c "mv C{}_R1.fq C{}_R1.fastq"
seq -w 10 | xargs -I {} bash -c "mv C{}_R2.fq C{}_R2.fastq"
```

Execute the `runAll` script.
```bash
cd /data2/users/tbruna3/metagenomics-classification-tools/CLARK
nohup ./runAll.sh > log &
```

The script runs CLARK sequentially for each input pair:
```bash
seq -w 21 | xargs -I {} bash -c "./classify.sh ../../inputs/C{}_R1.fastq ../../inputs/C{}_R2.fastq output/C{}"
```

# Full Version of CLARK

All described experiments were conducted with a light version of CLARK: CLARK-l. The light version requires lower amounts of RAM - **~2GB** compared to **~100GB** for normal version but this comes at a cost of lower accuracy.

* With access to a machine with sufficient ram, I've been able to run the full CLARK
* The runs of the full version differ quite significantly
* For example, the estimated abundances in the first input C01 are:
   * _Cutibacterium acnes_ abundance is **59.6%**, light CLARK estimated **33.3%**
   * _Escherichia coli_ abundance is **22.5%**, light CLARK estimated **50.7%**

The new results are in much better agreement with the KRAKEN results -- it is very important to run the full CLARK with large inputs.


