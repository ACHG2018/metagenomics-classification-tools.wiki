# Bowtie mapping and extracting unmapped reads
Workflow adopted: http://www.metagenomics.wiki/tools/short-read/remove-host-sequences

## Downloading HG19 bowtie2 index
`wget "ftp://ftp.ccb.jhu.edu/pub/data/bowtie2_indexes/hg19.zip"`

## Mapping Challenge reads to HG19 index and writing output in sam
### Standard bowtie run
`bowtie2 -x hg19 -1 C16_R1.fastq -2 C16_R2.fastq -S C16_mapped_and_unmapped.sam`

### Sensitive bowtie run
`bowtie2 -x hg19 -1 C16_R1.fastq -2 C16_R2.fastq -S C16_mapped_and_unmapped.sam --sensitive`

Use `--threads <n>` option to specify number of threads (n)

## Converting sam to bam
`samtools view -bS C16_mapped_and_unmapped.sam > C16_mapped_and_unmapped.bam`

## Separating unmapped reads 
`samtools view -b -f 12 -F 256 C16_mapped_and_unmapped.bam > C16_bothEndsUnmapped.bam`

## Sort bam file by read name
`samtools sort -n C16_bothEndsUnmapped.bam -o C16_bothEndsUnmapped_sorted.bam`

## Rewriting unmapped bam file as fastq files with each read pair separated
`bedtools bamtofastq -i C16_bothEndsUnmapped_sorted.bam -fq C16_host_removed_R1.fastq -fq2 C16_host_removed_R2.fastq`

# Metagenome assembly of unmapped reads
`metaspades.py -1 C16_host_removed_R1.fastq -2 C16_host_removed_R2.fastq --only-assembler -o ./metaspades_output/`

Use `-t <n>` to specify number of threads. 

Use `-m <n>` to specify amount of RAM. 

# BLAST search against challenge reference database (Qinwei's script)
`blastn -db precisionFDA.fasta -query ./metaspades_output/scaffolds.fasta -outfmt "6 qseqid sseqid qlen slen length pident evalue bitscore"`

