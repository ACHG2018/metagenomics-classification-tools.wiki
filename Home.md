# Tools Overview

| Tool  | Paper | Code | Tutorial | Our Results | Team Members |
|-------|--------|--------|--------|----|---|
| [Kraken](https://ccb.jhu.edu/software/kraken/) | [kraken-paper](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2014-15-3-r46) | [kraken-code](https://github.com/DerrickWood/kraken2) | [kraken-tutorial](http://ccb.jhu.edu/software/kraken/MANUAL.html)| [preliminary-results](https://github.com/ACHG2018/metagenomics-classification-tools/wiki/Kraken2) | Dongjo |
| [CLARK](http://clark.cs.ucr.edu/) | [clark-paper](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-015-1419-2) | [clark-code](http://clark.cs.ucr.edu/Tool/) |[clark-tutorial](http://clark.cs.ucr.edu/Overview/)| [CLARK-results](https://github.com/ACHG2018/metagenomics-classification-tools/wiki/CLARK) | [Tomas](https://github.com/tomasbruna) |
| [SURPI](http://chiulab.ucsf.edu/surpi/) | [surpi-paper](https://genome.cshlp.org/content/early/2014/05/16/gr.171934.113.full.pdf+html) | [surpi-code](https://github.com/chiulab/surpi)|[surpi-turial](http://chiulab.ucsf.edu/surpi/documentation/How_to_run_SURPI.pdf)| - | [Vishnu](https://github.com/VishnuRaghuram) |
| [MetaPhlAn2](http://huttenhower.sph.harvard.edu/metaphlan2) | [MetaPhlAn-paper](https://www.nature.com/articles/nmeth.2066) | [MetaPhlAn-code](https://bitbucket.org/biobakery/metaphlan2)|[MetaPhlAn-turial](https://bitbucket.org/biobakery/biobakery/wiki/metaphlan2)| [Tool Evaluation](https://github.com/ACHG2018/metagenomics-classification-tools/wiki/MetaPhlAn2) |Juichang Lu |
| [PaPrBaG]() | [PaPrBaG-paper](https://www.nature.com/articles/srep39194) | [PaPrBaG-code](https://github.com/crarlus/data4paprbag)||-|Vasanta | |
| [Phylosift]() | [Phylosift-paper](https://peerj.com/articles/243/)| [Phylosift-code](https://figshare.com/articles/PhyloSift_markers_database/5755404) | [Phylosift-tutorial](https://phylosift.wordpress.com/tutorials/running-phylosift/) |-|Yihao Ou | |
| Tool_benchmark | [review_paper](https://www.frontiersin.org/articles/10.3389/fmicb.2018.00749/full) | [Not_a_tool]()| [Review_results](https://compare.cbs.dtu.dk/inventory#pipeline)|  |Qinwei|
| [MetLab](https://github.com/norling/metlab) | [MetLab-paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0160334) | [MetLab-code](https://github.com/norling/metlab) | [MetLab-tutorial](https://github.com/norling/metlab/blob/master/INSTALL.md)| |Qinwei|
|[MetaSPAdes](http://cab.spbu.ru/software/spades/) |[MetaSPAdes-paper](https://www.ncbi.nlm.nih.gov/pubmed/28298430) |[MetaSPAdes-code](https://github.com/ablab/spades/tree/spades_3.12.0/assembler) | - | [MetaSPAdes-results](https://github.com/ACHG2018/metagenomics-classification-tools/tree/master/Bowtie2_MetaSPAdes/C16_unmapped_MetaSPAdes) | [Vishnu](https://github.com/VishnuRaghuram) |
|[bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) |[bowtie2-paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3322381/) |[bowtie2-code](https://github.com/BenLangmead/bowtie2) | [bowtie2-tutorial](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) | [bowtie-results](https://github.com/ACHG2018/metagenomics-classification-tools/wiki/Bowtie) | Vasanta |
|[MGmapper](https://cge.cbs.dtu.dk/services/MGmapper/)| [MGmapper paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0176469) | [MGmapper code](https://bitbucket.org/genomicepidemiology/mgmapper/src) | [MGmapper tutorial](https://bitbucket.org/genomicepidemiology/mgmapper) | [Preliminary evaluation](https://github.com/ACHG2018/metagenomics-classification-tools/wiki/MGmapper) | Juichang Lu|
## Retrieving NCBI taxonomy IDs
### Setup
1. Download pre-formatted DB for nt (nt.*tar.gz) from [NCBI](ftp://ftp.ncbi.nlm.nih.gov/blast/db/).
2. Download BLAST taxonomy DB from [NCBI](ftp://ftp.ncbi.nlm.nih.gov/blast/db/taxdb.tar.gz).
3. Extract all tar.gz to a directory.
4. Set environment variable indicating location of BLAST DB to be used in the BLAST run.

    `export BLASTDB=[path-to-dir]`

### BLAST
1. The input for `blastn`, `all.fasta`, was created by using `cat` on all of the reference genome for the challenge.
2. The taxonomy IDs were retrieved by running the following command:

    `blastn -db nt -query all.fasta -max_target_seqs 1 -max_hsps 1 -outfmt "6 qseqid staxid ssciname scomname pident evalue" -out refGenomeTaxMapping.tsv`

Refer to [this link](http://www.metagenomics.wiki/tools/blast/blastn-output-format-6) for details on supported output formats for blastn.