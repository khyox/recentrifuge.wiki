## Quick start
Let's suppose you have cloned the repo in `~/recentrifuge` and you would like to analyze and compare the [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/) output from samples _S1_, _S2_ and _S3_, for instance. Provided you have used `retaxdump` to populate `./taxdump`, the command would be:
```
~/recentrifuge/recentrifuge.py -f S1.out -f S2.out -f S3.out
``` 
Sometimes you have a lot of samples and you just want to "recentrifuge" all of them. If they are in the directory `my_outputs_dir`, you do that with just the following line:
```
~/recentrifuge/recentrifuge.py -f my_outputs_dir
``` 

## Details
The layout of the `recentrifuge` command is:
```
usage: recentrifuge.py [-h] [-V] (-f FILE | -r FILE | -l FILE) [-g] [-n PATH]
                       [-m INT] [-y NUMBER] [-k] [-o FILE] [-i TAXID]
                       [-x TAXID] [-s SCORING] [--sequential] [-a] [-c]
                       [-e OUTPUT_TYPE]
```
with the following optional arguments useful for Centrifuge output analysis:

```
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  -f FILE, --file FILE  Centrifuge output files. If a single directory is
                        entered, every .out file inside will be taken as a
                        different sample. Multiple -f is available to include
                        several samples. (default: None)
  -r FILE, --report FILE
                        Centrifuge/Kraken report files (multiple -r is
                        available to include several samples) (default: None)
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
  -s SCORING, --scoring SCORING
                        type of scoring to be applied, and can be one of
                        ['SHEL', 'LENGTH', 'LOGLENGTH', 'NORMA']
                        (default: SHEL)
  --sequential          deactivate parallel processing (default: False)
  -a, --avoidcross      avoid cross analysis (default: False)
  -c, --control         take the first sample as negative control (default:
                        False)
  -e OUTPUT_TYPE, --excel OUTPUT_TYPE
                        type of scoring to be applied, and can be one of
                        ['FULL', 'CMPLXCRUNCHER'] (default: FULL)
```
For example, to analyze the [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/) output:
*  from samples X1 (file _X1.nt_mhl30_k1_cf.out_), X2 (file _X2.nt_mhl30_k1_cf.out_) and X3 (file _X3.nt_mhl30_k1_cf.out_),
*  with negative control CTRL (file _CTRL.nt_mhl30_k1_cf.out_),
*  but excluding taxa assigned to _chordata_ (taxid 7711), _unclassified sequences_ (taxid 12908) and _other sequences_ (taxid 28384),
*  with the taxonomy files downloaded to /my/tax/dir,
*  and saving the output to _Xsamples.rcf.html_ file,

the command would be:

```
~/recentrifuge/recentrifuge.py -n /my/tax/dir -c -f CTRL.nt_mhl30_k1_cf.out -f X1.nt_mhl30_k1_cf.out -f X2.nt_mhl30_k1_cf.out -f X3.nt_mhl30_k1_cf.out -x 7711 -x 12908 -x 28384 -o Xsamples.rcf.html
``` 