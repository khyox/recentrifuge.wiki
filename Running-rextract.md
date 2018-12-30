## Overview
Rextract cherry-picks reads in the fastq input files in accordance with [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/) (or Kraken) classification. If you have cloned the repo in `~/recentrifuge` and, from your paired-ends FASTQ input files for sample _S1_ (`S1_R1.fastq` and `S1_R2.fastq`), you would like to extract reads assigned to the phylum Cyanobacteria (NCBI taxId 1117) or below, the command would be:
```
~/recentrifuge/rextract -f S1.out -i 1117 -1 S1_R1.fastq -2 S1_R2.fastq
``` 
## Details
The layout of the Rextract (`rextract`) command (ver. 0.27) is:
```
usage: rextract [-h] [-V] [-d] -f FILE [-l NUMBER] [-m NUMBER] [-n PATH]
                [-i TAXID] [-x TAXID] [-y NUMBER] (-q FILE | -1 FILE)
                [-2 FILE]
```
with the following optional arguments:

```
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  -d, --debug           increase output verbosity and perform additional
                        checks
  -f FILE, --file FILE  Centrifuge output file.
  -l NUMBER, --limit NUMBER
                        Limit of FASTQ reads to extract. Default: no limit
  -m NUMBER, --maxreads NUMBER
                        Maximum number of FASTQ reads to search for the taxa.
                        Default: no maximum
  -n PATH, --nodespath PATH
                        path for the nodes information files (nodes.dmp and
                        names.dmp from NCBI
  -i TAXID, --include TAXID
                        NCBI taxid code to include a taxon and all underneath
                        (multiple -i is available to include several taxid).
                        By default all the taxa is considered for inclusion.
  -x TAXID, --exclude TAXID
                        NCBI taxid code to exclude a taxon and all underneath
                        (multiple -x is available to exclude several taxid)
  -y NUMBER, --minscore NUMBER
                        minimum score/confidence of the classification of a
                        read to pass the quality filter; all pass by default
  -q FILE, --fastq FILE
                        Single FASTQ file (no paired-ends)
  -1 FILE, --mate1 FILE
                        Paired-ends FASTQ file for mate 1s (filename usually
                        includes _1)
  -2 FILE, --mate2 FILE
                        Paired-ends FASTQ file for mate 2s (filename usually
                        includes _2)
```
In case of a single fastq file (not paired-ends) and with the taxonomy files downloaded to /my/tax/dir, the command to issue in the example of the overview section would be:

```
~/recentrifuge/rextract -n /my/tax/dir -f S1.out -i 1117 -q S1.fastq
```