## Overview

The Centrifuge **nt** database is the NCBI **nt** database pre-processed so that it can be used by Centrifuge allowing rapid and sensitive classification within a huge range of organisms. 

In this page you will find the instructions to generate your own updated version of such database. For further details about the NCBI **nt** database, please consult the [[NCBI nt database section|Centrifuge-nt#ncbi-nt-database]] in this page. If you prefer to download my version of the database, please jump to the [[download section|Centrifuge-nt#download]].

## Instructions

You will need some high performance computing resources available to be able to generate the Centrifuge nt database. Typically, a _fat-node_ will do the job (I used a 32 cores machine with half a tebibyte memory and a fast scratch storage system). These are the step by step instructions:

1. The first step is to download the NCBI **nt** database and unzip it (both operations will take some time as it has tens of GiB):
```
mkdir nt
cd nt
wget ftp://ftp.ncbi.nih.gov/blast/db/FASTA/nt.gz
gunzip nt.gz
mv -v nt nt.fa
```
2. The same with the taxdump databases (this is the shorter step):
```
mkdir taxonomy
cd taxonomy
wget ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz
tar xvzf taxdump.tar.gz
cd ..
```
3. We need to properly generate the accession to taxid mapping file (that will exceed 10 GiB), using the following commands:
```
wget "ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_*.accession2taxid.gz"
gunzip -c nucl_gss.accession2taxid.gz | awk -v OFS='\t' '{print $2, $3}' >> acc2tax.map
gunzip -c nucl_gb.accession2taxid.gz | awk -v OFS='\t' '{print $2, $3}' >> acc2tax.map
gunzip -c nucl_est.accession2taxid.gz | awk -v OFS='\t' '{print $2, $3}' >> acc2tax.map
gunzip -c nucl_wgs.accession2taxid.gz | awk -v OFS='\t' '{print $2, $3}' >> acc2tax.map
```
4. Last but not least, we issue the Centrifuge command that will generate the Centrifuge nt database (this is the part that actually benefits from high performance computing): 
```
centrifuge-build -p 32 --bmax 1342177280 --conversion-table acc2tax.map --taxonomy-tree taxonomy/nodes.dmp --name-table taxonomy/names.dmp nt.fa nt
```
The last process will finish with a line like this:
```
Total time for call to driver() for forward index: HH:MM:SS
```
That is the time of the last step. In our case (using 32 cores) it took 17:16:47. As this is not a short time, if `centrifuge-build` is launched not using a batch system but in an interactive session, I strongly recommend using any mechanism to protect the process from unintentional interruptions, for instance by `nohup`: 
```
nohup centrifuge-build -p 32 --bmax 1342177280 --conversion-table acc2tax.map --taxonomy-tree taxonomy/nodes.dmp --name-table taxonomy/names.dmp nt.fa nt &
```
And `tail -f nohup.out` to safely follow the progress.

## Download

As an alternative to generate your own database, you can download the last version that I have generated:
* Version: NCBI **nt** database downloaded in August 2017.
* 7z ultra-compressed file (58.2 Gb): [DOWNLOAD nt.cf.7z FILE](http://som1.ific.uv.es/nt/nt.cf.7z)
* Contents: The files uncompressed are `nt.1.cf`, `nt.2.cf` and `nt.3.cf`, with a total size of about 90 GiB.
* The md5 file: [DOWNLOAD nt.cf.7z.md5 FILE](http://som1.ific.uv.es/nt/nt.cf.7z.md5)

After downloading both files, you could check the MD5 checksum with the command: 
```
md5sum -c nt.cf.7z.md5
```
You can extract the contents just with:
```
7z e nt.cf.7z
```
## Details
### NCBI nt Database

It is not true that the NCBI **nt** database contains all the sequences from the NCBI nucleotide databases. Currently, it contains "_all traditional divisions of GenBank, EMBL, and DDBJ excluding GSS, STS, PAT, EST, HTG, and WGS_". So, it does include:

DB | Contents
:---:|:---
TSA | Transcriptome shotgun data
ENV | Environmental samples
PHG | Phages
BCT | Bacteria
INV | Invertebrates
VRL | Viruses
MAM | Other mammals
PLN | Plants
SYN | Synthetic
VRT | Other vertebrates
UNA | Unannotated
PRI | Primates
ROD | Rodents
HTC | High-throughput cDNA

and it does NOT include:

DB | Contents
:---:|:---
GSS | Genome survey sequences
STS | Sequence tagged sites
PAT | Patented sequences
EST | Expressed sequence tags
HTC | High-throughput cDNA
WGS | Whole-genome shotgun data 

From these latter, in addition to **nt**, the following databases are downloadable from NCBI:

DB | Compressed filename(s)
:---:|:---
STS | sts.gz
PAT | patnt.gz
EST | est_human.gz, est_mouse.gz, est_others.gz
HTC | htgs.*tar.gz

The WGS sequences can be downloaded on a project-basis approach. 