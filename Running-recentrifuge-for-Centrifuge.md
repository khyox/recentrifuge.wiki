## Quick start
Let's suppose you have installed Recentrifuge with `pip` or cloned the repo in `~/recentrifuge`, and you would like to analyze and compare the [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/) output from samples _S1_, _S2_ and _S3_, for instance. Provided you have already used `retaxdump` to populate `./taxdump`, the command would be:
```
~/recentrifuge/rcf -f S1.out -f S2.out -f S3.out
``` 
where you should exclude the `~/recentrifuge/` part for `pip` installations in this and future command-lines. 

Sometimes you have a lot of samples and you just want to "recentrifuge" all of them. If they are in the directory `my_outputs_dir`, you achieve that with the following line:
```
~/recentrifuge/rcf -f my_outputs_dir
``` 

***
**IMPORTANT**: Running [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/) with the `-k 1` option is strongly recommended, as it will force the LCA (Lowest Common Ancestor) strategy for classification, ensuring just a single call per read at most, as it's the default behavior in other taxonomic classification softwares. If a different setting is used in Centrifuge, then Recentrifuge statistics will be based on calls instead of reads. 
***


## Details
### File format
Recentrifuge reads the direct raw output from Centrifuge and shows diverse descriptive statistics. For example, for a rare environmental sample "centrifuged" with minimum hit length (MHL) set to 35 and "recentrifuged" with MHL filtered to 50, the Recentrifuge console output is:
```
Loading output file EnvSample_mhl35_k1_cf.out... OK!
  Seqs read: 2_828_017	[698.21 Mnt]
  Seqs clas: 468_295	(83.44% unclassified)
  Seqs pass: 314_510	(32.84% rejected)
  Scores: min = 50.0, max = 207.3, avr = 105.4
  Length: min = 80 nt, max = 302 nt, avr = 258 nt
  2796 taxa with assigned reads
Building from raw data... EnvSample_mhl35_k1_cf sample OK!
Load elapsed time: 3.6 sec
```
Please do not use additional options with Centrifuge (e.g., `--verbose`) that affect the output format, because they will add lines that Recentrifuge will not understand. In case you already have a Centrifuge output file generated with the `--verbose` flag, you may just remove the extra lines before the header of the output table and Recentrifuge/Rextract will be able to successfully parse it.

### Scoring schemes
There are different options to score the reads classified by Centrifuge, which could be selected with the option _-s/--scoring_. Recentrifuge supports the following scoring schemes for Centrifuge:

* **SHEL** (_Single Hit Equivalent Length_): This is a score value roughly equivalent to the length in pair bases of a single hit to the database. It is calculated as the square root of the Centrifuge score, plus 15. This is currently the default scoring scheme for Centrifuge data in Recentrifuge.
* **LENGTH**: The score of a read will be its length (or the combined length of mate pairs).
* **LOGLENGTH**: Logarithm (base 10) of the length score.
* **NORMA**: This score is the normalized score SHEL / LENGTH in percentage, so it takes into account both the assignment quality and the length of the read. 

The last three scoring schemes are very useful when there are reads with a diverse order of magnitude in length, like in nanopore sequencing.

For every scoring scheme, the `minscore` parameter works for the calculated SHEL score of the read. So, for example, a `minscore` of 35 (indicated with the `-y 35` option) will filter the same reads independently of the scoring scheme selected.

## Advanced example
Let's review a more complex example in depth: to analyze the [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/) output:
*  from samples X1 (file _X1.nt_mhl30_k1_cf.out_), X2 (file _X2.nt_mhl30_k1_cf.out_) and X3 (file _X3.nt_mhl30_k1_cf.out_),
*  with ONE negative control (file _CTRL.nt_mhl30_k1_cf.out_),
*  but excluding taxa assigned to _chordata_ (taxid 7711), _unclassified sequences_ (taxid 12908) and _other sequences_ (taxid 28384),
*  with the taxonomy files downloaded to /my/tax/dir,
*  and saving the output to _Xsamples.rcf.html_ file (and to _Xsamples.rcf.xls_),

the command would be:

```
~/recentrifuge/rcf -n /my/tax/dir -c 1 -f CTRL.nt_mhl30_k1_cf.out -f X1.nt_mhl30_k1_cf.out -f X2.nt_mhl30_k1_cf.out -f X3.nt_mhl30_k1_cf.out -x 7711 -x 12908 -x 28384 -o Xsamples.rcf.html
``` 

The complete guide to `rcf` options and flags is in the [[Recentrifuge command line page|Recentrifuge-command-line]]. 