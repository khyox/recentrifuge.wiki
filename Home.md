# Recentrifuge
**Robust comparative analysis and contamination removal for metagenomic data**

BioRxiv (2017) doi: https://doi.org/10.1101/190934

***

Welcome to the Recentrifuge wiki! 

## Installation
#### Overview
* Requirements: Python 3.6 is required. No modules beyond Python Standard Library ones are currently used by Recentrifuge.
* Getting the code: just clone the repo.
* Getting the databases: in the cloning dir, execute `retaxdump.py`. It will download and unzip the required local databases from NCBI servers under the subdirectory `taxdump`.

#### Details
Python version under 3.6 is no supported as Recentrifuge uses new syntax features of Python 3.6 like syntax for variable annotations ([PEP 526](https://www.python.org/dev/peps/pep-0526/)) and formatted string literals ([PEP 498](https://www.python.org/dev/peps/pep-0498/)). The syntax for type annotations was introduced in Python 3.5 ([PEP 484](https://www.python.org/dev/peps/pep-0484/)) but it is with Python 3.6 when it has achieved maturity for variable annotations. Powerful tools for [static type analysis](https://en.wikipedia.org/wiki/Static_program_analysis) in Python have evolved along with these standards. The development of Recentrifuge includes checks with [pylint](https://www.pylint.org/) and [mypy](http://www.mypy-lang.org). A code whose aim is to perform robust comparative metagenomic analysis is a very good candidate for robust coding.

## Running
#### Overview
Let's suppose you have cloned the repo in `~/recentrifuge` and you would like to analyse and compare the [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/) output from samples _S1_, _S2_ and _S3_, for instance. The command would be:
```
~/recentrifuge/recentrifuge.py -f S1.out -f S2.out -f S3.out
``` 

#### Details
The layout of the Recentrifuge command is:
```
usage: recentrifuge.py [-h] [-V] (-f FILE | -r FILE) [-v] [-n PATH] [-m INT]
                       [-k] [-o FILE] [-i TAXID] [-x TAXID] [-s SCORING]
                       [--sequential] [-a] [-c]
```
with the following optional arguments:

```
optional arguments:
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  -f FILE, --file FILE  Centrifuge output files (multiple -f is available to
                        include several samples in plot) (default: None)
  -r FILE, --report FILE
                        Centrifuge/Kraken report files (multiple -r is
                        available to include several samples in plot)
                        (default: None)
  -v, --verbose         increase output verbosity (default: 0)
  -n PATH, --nodespath PATH
                        path for the nodes information files (nodes.dmp and
                        names.dmp from NCBI) (default: ./taxdump)
  -m INT, --mintaxa INT
                        minimum taxa to avoid collapsing one level to the
                        parent one (default: 10)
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
                        ['SHEL', 'LENGTH', 'LOGLENGTH', 'NORMA'] (default:
                        SHEL)
  --sequential          deactivate parallel processing (default: False)
  -a, --avoidcross      avoid cross analysis (default: False)
  -c, --control         take the first sample as negative control (default:
                        False)
```
For example, to analyse the [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/) output:
*  from samples X1 (file _X1.nt_mhl30_k1_cf.out_), X2 (file _X2.nt_mhl30_k1_cf.out_) and X3 (file _X3.nt_mhl30_k1_cf.out_),
*  with negative control CTRL (file _CTRL.nt_mhl30_k1_cf.out_),
*  but excluding taxa assigned to _chordata_ (taxid 7711), _unclassified sequences_ (taxid 12908) and _other sequences_ (taxid 28384),
*  with the taxonomy files downloaded to /my/tax/dir,
*  and saving the output to _Xsamples.rcf.html_ file,

the command would be:

```
~/recentrifuge/recentrifuge.py -n /my/tax/dir -c -f CTRL.nt_mhl30_k1_cf.out -f X1.nt_mhl30_k1_cf.out -f X2.nt_mhl30_k1_cf.out -f X3.nt_mhl30_k1_cf.out -x 7711 -x 12908 -x 28384 -o Xsamples.rcf.html
``` 
***

Sorry, documentation in preparation. Expect this page to change often to accommodate new material.

***

If you find the code useful and use it in your research, please consider to cite the pre-print (https://doi.org/10.1101/190934). Thanks!