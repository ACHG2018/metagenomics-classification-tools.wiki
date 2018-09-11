# PrecisionFDA
## CDRH Biothreat Challenge


The Precision FDA Challenge can be found at the following website.
https://precision.fda.gov/challenges/3

A set of 15 mock clinical and 6 in silico metagenomics samples were provided.
The challenge is to provide a pipeline that will estimate the composition of the target (microbe) short reads, basically provide the microbial composition in the samples provided.

bowtie2 was used to map the reads against a human genome obtained from NCBI. The unmapped reads are pulled out and then mapped against reference microbial genomes to check for matches.

### bowtie2:

Creating an index file of the human genome:

```
$ bowtie2-build humangenome.fasta index.fasta
```

Map the challenge files to the index file:

```
$ bowtie2 –x index -1 C16_R1.fastq -2 C16_R2.fastq –S C16_human_out.sam
```

Convert sam to bam:

```
$ samtools view –S –b C16_human_out.sam > C16_human_out.bam 
```

Sorting the bam file:

```
$ samtools sort C16_human_out.bam –o human.sorted.bam 
```

Get the unmapped reads:

```
$ samtools view –f 12 -F 256 C16_human.sorted.bam > C16_human.unmapped.bam
```
Sorting the file to get the paired reads next to each other

```
$ samtools sort -n C16_human_bothendsunmapped.bam -o C16_human_bothendsunmapped_sorted.bam
```

Splitting paired end reads and converting bam to fastq

```
$ bedtools bamtofastq -i C16_human_bothendsunmapped_sorted.bam -fq C16_human_unmapped_read1.fastq -fq2 C16_human_unmapped_read2.fastq
```