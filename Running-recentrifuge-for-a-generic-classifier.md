## Taxonomic classifiers with direct support

Recentrifuge includes direct support for results from [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/), [LMAT](https://computation.llnl.gov/projects/livermore-metagenomics-analysis-toolkit), [CLARK](http://clark.cs.ucr.edu/), and [Kraken](http://ccb.jhu.edu/software/kraken2/index.shtml). If you have data from these classifiers, please proceed, respectively to:
 * [[Centrifuge results|Running-recentrifuge-for-Centrifuge]],
 * [[LMAT results|Running-recentrifuge-for-LMAT]],
 * [[CLARK, CLARK-l, or CLARK-S results|Running-recentrifuge-for-CLARK]],
 * [[Kraken1 or Kraken2 results|Running-recentrifuge-for-Kraken]].

In any other case, proceed to the next section.

## Requisites for generic support

One of the cornerstones of Recentrifuge's robust approach is to consider and propagate the confidence level of taxonomic assignments throughout the analysis. A well-known principle in Physics says "_every measurement with its uncertainty_," and Recentrifuge honors this. The confidence level of a taxonomic assignment scores it, thus indicating us how reliable it is. If we don't have a score, we lack a direct quantitative measure of the reliability that any taxon is really present in our samples.

In practice, this means that Recentrifuge only supports data from taxonomic classifiers providing any kind of confidence level for their assignments. Beyond that, as Recentrifuge works on a read-by-read basis, it requires primary information available for each read analyzed.

## Format for generic support

### Overview

Recentrifuge can parse files with comma-separated values (CSV), tab-separated values (TSV), or space-separated values (SSV), with a line per each sequenced read processed in a sample of the dataset. Per read/line Recentrifuge requires at least the following data:
* The NCBI taxonomic identifier if the assignment is positive, or any code in case of unclassified read.
* Any confidence level for the assignment.
* The length of the read.

### Details

The format of the data files is passed to Recentrifuge using the `--format` command-line option followed by a string, such as in `--format "TYP:TSV, TID:2, LEN:4, SCO:5, UNC:0"`. The string is composed for the next comma-separated fields with 3 letters indicating the name of the field and the value of the field separated by a colon. The fields are:
* The TYPe of file (TYP), and the accepted values are CSV, TSV or SSV.
* The column number for the NCBI Taxonomic IDentifier (TID).
* The column number for the LENngth (LEN) of the read.
* The column number for the SCOre (SCO) given to the assignments.
* The code in the TID column that indicated that a read is UNClassified (UNC).

For the column numbers, the accepted values are positive integers, thus starting with 1. The order of the fields in the format string is arbitrary. If there are repeated fields, Recentrifuge attends to the last value. Spaces around commas and colons in the format string are tolerated.

When parsing the data files, Recentrifuge will remove double-quotes or spaces around the data, which is typically useful for some CSV formats.

### Examples

#### CSV files

Example of TYPe of file CSV with data enclosed in double-quotes and header, Taxonomic IDs in the 3rd col, LENgth of reads in the 2nd col, SCOre of assignments in the 4th col, and the UNClassified code is `NA`. File head:

```
#label,length,taxid,score,read-type
"read01","200","9606","30","paired-end"
"read02","200","9606","31","paired-end"
"read03","200","9606","32","paired-end"
"read12","200","NA","-","paired-end"
```
The correspondent format string is `TYP:CSV,TID:3,LEN:2,SCO:4,UNC:NA` or equivalent (for instance, the string `UNC: NA, TYP: csv, LEN: 2, TID: 3, SCO: 4` is equivalent).

#### TSV files

Example of TYPe of file TSV with no header, Taxonomic IDs in the 2nd col, LENgth of reads in the 4th col, SCOre of assignments in the 5th col, and the UNClassified code is `0`. File head:

```
RR01	9606	SEQEX2	111	50
RR02	9606	SEQEX2	111	51
RR03	0	SEQEX2	150	-
RR04	9606	SEQEX2	111	52
```
The correspondent format string is `TYP:TSV,TID:2,LEN:4,SCO:5,UNC:0` or equivalent.

#### SSV files

Example of TYPe of file SSV with header, Taxonomic IDs in the 2nd col, LENgth of reads in the 4th col, SCOre of assignments in the 5th col, and the UNClassified code is `*`. File head:

```
label tid sequencer len score
READ01 9606 NANOPORE 1589 50
READ02 * - 244 -
READ03 9606 NANOPORE 2106 51
READ04 9606 NANOPORE 849 52
```
The correspondent format string is `TYP:ssv,TID:2,LEN:4,SCO:5,UNC:*` or equivalent.
