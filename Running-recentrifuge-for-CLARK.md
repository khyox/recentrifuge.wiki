## Quick start
Let's suppose you have cloned the repo in `~/recentrifuge`, you have used `retaxdump` to populate `./taxdump`, and now you would like to analyze and compare the [CLARK(S)](http://clark.cs.ucr.edu/) output from samples _S1_, _S2_ and _S3_. In this case, the command would be:
```
~/recentrifuge/recentrifuge.py -k S1.csv -k S2.csv -k S3.csv
``` 
Often you have a dataset with a lot of samples and you just want to "recentrifuge" all of them. If they are in the directory `my_CLARK_outputs_dir`, you do that with the following line:
```
~/recentrifuge/recentrifuge.py -k my_CLARK_outputs_dir
``` 

## Details
There are different options to score the reads classified by CLARK. Recentrifuge support the following scoring schemes for CLARK, which could be selected with the option _-s/--scoring_.:
* **SHEL** (_Single Hit Equivalent Length_): This is a score value in pair bases roughly equivalent to a single hit to the database. In CLARK, between the two assignments, this is the score result of the top or the classified one. This is the default scoring scheme.
* **LENGTH**: The score of a read will be its length (or the combined length of mate pairs). Useful when there are reads with variable length.
* **LOGLENGTH**: Logarithm (base 10) of the length score. Useful when there are reads with diverse order of magnitude in length, like in nanopore sequencing.
* **NORMA**: This score is the normalized score SHEL / LENGTH, so it takes into account both the assignment quality and the length of the read. Very useful when both the score assignments and lengths are variable among the reads, like in nanopore sequencing.
* **CLARK**: This scoring scheme is only available for CLARK, and it takes as score for a read the confidence score,  `conf=h1/(h1+h2)`, or `1-conf=h2/(h1+h2)` in case the majority of a read is not classified (1st assignment unclassified). 

## Further details
The complete guide to the `recentrifuge` options and flag is in the [[Recentrifuge command line page|Recentrifuge-command-line]]. For (a more complex) example, in order to analyze the [CLARK(S)](http://clark.cs.ucr.edu/) output:
* with the taxonomy files downloaded to /my/tax/dir,
* from samples X1 (file _X1.csv_), X2 (file _X2.csv_) and X3 (file _X3.csv_),
* with two negative controls (files _CTRL1.csv_ and _CTRL2.csv_),
* saving the output to _Xsamples.rcf.html_ file,
* with the scoring referred to the confidence score (_conf_) per read calculated by CLARK,
* filtering reads with _0.3_ as a minimum value for such confidence, 
* for the general samples (except negative controls), with 20 as the minimum number of reads assigned to one clade to avoid collapsing it to the parent clade,
* with 10 for this last parameter but referred to the control samples,
* and excluding the reads assigned to humans (taxid 9606),

the command would be:
```
~/recentrifuge/recentrifuge.py -n /my/tax/dir -k CTRL1.csv -k CTRL2.csv -k X1.csv -k X2.csv -k X3.csv -c 2 -o Xsamples.rcf.html -s CLARK -y 0.3 -m 20 -w 10 -x 9606  
``` 