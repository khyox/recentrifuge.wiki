This page includes topics of interest in case of issues or suspected troubles in the use of Recentrifuge package.

## Mismatch between NCBI database versions

The mismatch of the versions of the NCBI database between Recentrifuge and the taxonomic classification engine is not usually a big problem, as long as the Recentrifuge database is more recent and the one used by the classifier is not very old.

* If the taxonomic classification engine uses a newer database, Recentrifuge could miss some new taxids (taxonomic identifiers). Please, use `retaxdump` regularly to keep an updated version of the NCBI taxonomic database used by Recentrifuge. 

* If the taxonomic classifier uses an old NCBI database, Recentrifuge could miss some obsolete or merged taxonomic identifiers. Please keep the NCBI taxonomic database used by your classification engine updated, since the database is evolving rapidly. If your data is old, you may benefit from reanalyzing your dataset with updated database and software releases.

When parsing your samples, if Recentrifuge detects orphan taxids (those without a known parent in the NCBI taxonomic tree), it issues a warning like:
```
Warning! 4 orphan taxids (rerun with --debug for details)
```
In this case, or if you are unsure of the effects of the NCBI database mismatch between Recentrifuge and your taxonomic classifier, or any other problem related to the taxonomic identifiers, we suggest using the debug flag (`-d` or `--debug`) in `rcf`. The debugging mode enables the taxid-loss tests, which provide details about the number of orphan taxids and the number of orphan sequences (those sequences afflicted by being assigned to an orphan taxid). Bellow is an example of real output for a CLARK-S sample:
```
  Checking taxid loss (orphans)...
  Warning! Orphan taxid=697046
  Warning! Orphan taxid=758602
  Warning! Orphan taxid=1870930
  Warning! Orphan taxid=2071623
  WARNING! 4 orphan taxids (0.25% of accepted)
    and 6 orphan sequences (0.001% of accepted)
```
In this particular case, the first three taxonomic identifiers were merged into other taxids recently, during the previous months. The last one is currently unknown for the NCBI taxonomic database (as of Dec 30, 2018). Those taxids affected a tiny fraction of the reads, but they sometimes could represent organisms critical to the results. 

In summary, our recommendation is to keep both databases updated and use the debug flag (`-d`) in Recentrifuge (`rcf`) to clear up doubts.

## Number of total accumulated reads is less than the accepted reads

The number of total accumulated reads (those counts shown for "root" in a sample by Recentrifuge) can be less than the number of accepted reads.  Recentrifuge gives info about this situation:
```
  Check for more seqs lost ([in/ex]clude affects)... 
  Info: 902451 additional seqs discarded (83.560% of accepted)
```

On the other hand, if the values are the same, the message is:
```
  Check for more seqs lost ([in/ex]clude affects)... OK!
```
The main reason for the mismatch between the number of total accumulated reads and accepted reads is the use of exclusion (`-x` flag) or inclusion (`-i` flag) in `rcf`. 

## Issues with LMAT plasmids

If you add the file `plasmid.names.txt` to the `taxdump` directory as detailed [[here|Installation#support-for-lmat-plasmids-classification]] in order to include LMAT plasmids classifications in your results, Recentrifuge will detect and parse it. Typically, Recentrifuge performs a sanity check for inconsistencies in the plasmid data and outputs a summary with the relevant information. If you have issues with the LMAT plasmids, please enable the debugging flag is active (`-g`) to `rcf`, since then Recentrifuge will give details. Please see the subsection [["More about plasmids"|Running-recentrifuge-for-LMAT#more-about-plasmids]] for more information.