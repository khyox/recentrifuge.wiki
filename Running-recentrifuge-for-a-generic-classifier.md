## Taxonomic classifiers with direct support

Recentrifuge includes direct support for results from [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/), [LMAT](https://computation.llnl.gov/projects/livermore-metagenomics-analysis-toolkit), [CLARK](http://clark.cs.ucr.edu/), and [Kraken](http://ccb.jhu.edu/software/kraken2/index.shtml). If you have data from these classifiers, please proceed, respectively to:
 * [[Centrifuge results|Running-recentrifuge-for-Centrifuge]],
 * [[LMAT results|Running-recentrifuge-for-LMAT]],
 * [[CLARK, CLARK-l, or CLARK-S results|Running-recentrifuge-for-CLARK]],
 * [[Kraken1 or Kraken2 results|Running-recentrifuge-for-Kraken]].

In any other case, proceed to the next section.

## Requisites for generic support

One of the cornerstones of Recentrifuge's robust approach is to consider and propagate the confidence level of taxonomic assignments throughout the analysis. A well-known principle in Physics says "every measurement with its uncertainty," and Recentrifuge honors this. The confidence level of a taxonomic assignment scores it, thus indicating us how reliable it is. If we don't have a score, we lack a direct quantitative measure of the reliability that any taxon is really present in our samples.

In practice, this means that Recentrifuge only supports data from taxonomic classifiers providing any kind of confidence level for their assignments. Beyond that, as Recentrifuge works on a read-by-read basis, it requires primary information available for each read analyzed.



