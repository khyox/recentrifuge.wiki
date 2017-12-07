## Quick start
Let's suppose you have cloned the repo in `~/recentrifuge` and you would like to analyse and compare the [LMAT](https://computation.llnl.gov/projects/livermore-metagenomics-analysis-toolkit) output from several samples. Provided you have used `retaxdump` to populate `./taxdump` and you have each sample in one different subdirectory under the current one, you can put Recentrifuge to work with just the following line:

```
~/recentrifuge/recentrifuge.py -l .
``` 
If you would like to include LMAT plasmids classifications in your results, please add the LMAT file `plasmid.names.txt` to the `taxdump` directory as detailed [here](/Installation#support-for-lmat-plasmids-classification).

## Details
The above-stated solution is Recentrifuge LMAT automatic mode: it searches for directories not starting with a dot under the current one and, in each of them, it will suppose that a set of LMAT output files resides (typically `Long.file.name.ending.in_output??.out`, where the `??` goes from 0 to the number of cores used by LMAT minus one). Then, Recentrifuge will load each sample in parallel, parsing sequentially the output files under each of those subdirectories. Obviously, this is the most convenient mode of operation of Recentrifuge for large sets of samples analyzed by LMAT, to avoid specifying them one by one.

In case you want to be more specific about the place of the samples to be processed, you can specify the directory that contains the output files for each sample. So, if the samples _S1_, _S2_ and _S3_, for instance, are in the directories `./setA/S1`, `./setA/S2`, `./setB/S3`, respectively, the command would be:
```
~/recentrifuge/recentrifuge.py -l ./setA/S1 -l ./setA/S2 -l ./setB/S3
``` 
Finally, if you happen to have several samples analyzed by LMAT in the same directory, you can select them one by one. For example, if the samples _S10_, _S11_ and _S12_ are together in the directory `./all_samples`, the command would be:
```
~/recentrifuge/recentrifuge.py -l ./all_samples/S10 -l ./all_samples/S11 -l ./all_samples/S12  
``` 
You can mix the two latter approaches, as Recentrifuge will detect if, for the LMAT output files to be parsed, you are selecting a whole directory or just a file prefix to be used inside a directory.

## More details
The layout of the `recentrifuge` command is:
```
usage: recentrifuge.py [-h] [-V] (-f FILE | -r FILE | -l FILE) [-g] [-n PATH]
                       [-m INT] [-y NUMBER] [-k] [-o FILE] [-i TAXID]
                       [-x TAXID] [-s SCORING] [--sequential] [-a] [-c]
                       [-e OUTPUT_TYPE]
```
with the following arguments useful for LMAT output analysis:

```
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  -l FILE, --lmat FILE  LMAT output dir or file prefix. If just "." is
                        entered, every subdirectory under the current
                        directory will be taken as a sample and scanned
                        looking for LMAT output files. Multiple -l is
                        available to include several samples in plot.
                        (default: None)
  -g, --debug           increase output verbosity and perform additional
                        checks (default: False)
  -n PATH, --nodespath PATH
                        path for the nodes information files (nodes.dmp and
                        names.dmp from NCBI) (default: ./taxdump)
  -m INT, --mintaxa INT
                        minimum taxa to avoid collapsing one level to the
                        parent one (default: 10)
  -y NUMBER, --minscore NUMBER
                        minimum score/confidence of the classification of a
                        readto pass the quality filter. All pass by default.
                        (default: None)
  -k, --nokollapse      show the "cellular organisms" taxon (default: False)
  -o FILE, --outhtml FILE
                        HTML output file (if not given the filename will be
                        inferred from input files) (default: None)
  -i TAXID, --include TAXID
                        NCBI taxid code to include a taxon and all underneath
                        (multiple -i is available to include several taxid).
                        By default all the taxa is considered for inclusion.
                        (default: [])
  -x TAXID, --exclude TAXID
                        NCBI taxid code to exclude a taxon and all underneath
                        (multiple -x is available to exclude several taxid)
                        (default: [])
  --sequential          deactivate parallel processing (default: False)
  -a, --avoidcross      avoid cross analysis (default: False)
  -c, --control         take the first sample as negative control (default:
                        False)
  -e OUTPUT_TYPE, --excel OUTPUT_TYPE
                        type of scoring to be applied, and can be one of
                        ['FULL', 'CMPLXCRUNCHER'] (default: FULL)
```
As a more complete example, to analyse the the [LMAT](https://computation.llnl.gov/projects/livermore-metagenomics-analysis-toolkit) output:
*  with the taxonomy files downloaded to /my/tax/dir,
*  from samples X1 (in directory ./A/X1), X2 (in directory ./B/X1), X3 (in directory ./C/X3) and X4 (in directory ./C/X4),
*  with negative control CTRL (in directory ./CTRL),
*  excluding reads with a LMAT classification score under -1.0,
*  excluding taxa (un)assigned to _cellular organisms_ (taxid 131567) and assigned to _chordata_ (taxid 7711),
*  with the output Excel in cmplexCruncher format,
*  and saving the output to _Xsamples.rcf.html_ file,

the command would be:

```
~/recentrifuge/recentrifuge.py -n /my/tax/dir -l ./CTRL -l ./A/X1 -l ./B/X2 -l ./C/X3 -l ./D/X4 -c -y -1.0 -x 131567 -x 7711 -e CMPLXCRUNCHER -o Xsamples.rcf.html
``` 