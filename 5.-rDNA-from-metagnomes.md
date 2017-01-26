##### Identification of rDNA in metagenomic samples

In shotgun metagenomic sequences we can also identify rDNA fragments and perform a taxonomic classification in a similar fashion we do with amplicon data. There are different approaches to identify rDNAs in metagenomic samples, we can use profile methods approaches like [rRNASelector](http://www.ezbiocloud.net/sw/rrnaselector), filtering algorithms like [SortMeRNA](http://bioinfo.lifl.fr/RNA/sortmerna/),sequence similarity searches using blastn or more complex using more complex sequence aligners like [PyNAST](http://biocore.github.io/pynast/) or [SINA](http://www.arb-silva.de/aligner). All this methods rely on some of the specialised rRNA databases like [RDP](https://rdp.cme.msu.edu/), [GreenGenes](http://greengenes.lbl.gov/cgi-bin/nph-index.cgi) or [SILVA](https://www.arb-silva.de/). 
We will use SortMeRNA, it has a trade-off between accuracy and speed using SILVA as reference database. Afterwards, we will perform the taxonomic annotation using SILVAngs.

To use SortMeRNA first we need to index the databases:

```bash
cd ~/Desktop/microbeco_course/analysis/1-read-level-analysis/1-rRNA-identification

indexdb_rna --ref /usr/local/bioinf/sortmerna/rRNA_databases/silva-bac-16s-id90.fasta,/usr/local/bioinf/sortmerna/index/silva-bac-16s-db:\
/usr/local/bioinf/sortmerna/rRNA_databases/silva-arc-16s-id95.fasta,/usr/local/bioinf/sortmerna/index/silva-arc-16s-db:\
/usr/local/bioinf/sortmerna/rRNA_databases/silva-euk-18s-id95.fasta,/usr/local/bioinf/sortmerna/index/silva-euk-18s-db
```
And then we will be ready to identify the reads which are potentially rDNAs:
```bash
cd ~/Desktop/microbeco_course/analysis/1-read-level-analysis/1-rRNA-identification

sortmerna --reads ~/Desktop/microbeco_course/analysis/0-pre-processing/2-quality-trimming/merged/OSD102.qc.fasta \
--ref /usr/local/bioinf/sortmerna/rRNA_databases/silva-bac-16s-id90.fasta,/usr/local/bioinf/sortmerna/index/silva-bac-16s-db:\
/usr/local/bioinf/sortmerna/rRNA_databases/silva-arc-16s-id95.fasta,/usr/local/bioinf/sortmerna/index/silva-arc-16s-db:\
/usr/local/bioinf/sortmerna/rRNA_databases/silva-euk-18s-id95.fasta,/usr/local/bioinf/sortmerna/index/silva-euk-18s-db \
--fastx \
--aligned OSD102_rDNA
```

Before submitting the sequences to SILVAngs we should check if we have duplicated headers. SILVAngs only uses the first field of the fasta header. If we have a look at our sequences, we see that we have duplicates:

```bash
cd /home/manager/Desktop/microbeco_course/analysis/1-read-level-analysis/1-rRNA-identification

grep '>' OSD102_rDNA.fasta | cut -f1 -d ' '| sort | uniq -d | head -n 10
```

We can use some [awk](https://en.wikipedia.org/wiki/AWK) magic to remove the space on the fasta header:

```bash
awk '{$0 ~ /^>/ ? gsub(" ","_") : $0; print}' OSD102_rDNA.fasta > OSD102_rDNA.silvangs.fasta
```
or we can follow a much easier approach using reformat.sh from BBtools:

```bash
reformat.sh in=OSD102_rDNA.fasta out=OSD102_rDNA.silvangs.fasta underscore=t
```

Now we will be ready to upload the file OSD102_rDNA.silvangs.fasta to [SILVAngs](https://www.arb-silva.de/ngs/). The sequences have been already analysed and you can get the results from:

```bash
wget 'https://owncloud.mpi-bremen.de/index.php/s/eaB3ChiDG6i9C6M/download?path=%2Fcourses%2Fmetagenomics%2Fmicrobeco2015%2FSILVAngs&files=resultarchive-Microbeco_course_2015.zip' -O Microbeco2015-SILVAngs.zip
```

We will have a look at the [Krona](https://github.com/marbl/Krona/wiki) plots to see the different taxonomic classifications:

```bash
unzip Microbeco2015-SILVAngs.zip

firefox results/ssu/tax_breakdown/krona/microbeco_course_2015---ssu---krona----Total---sim_93---tax_silva---td_20.html &
```
