## Command layout

The layout of the `recentrifuge` command (ver. 0.20) is:
```
usage: recentrifuge.py [-h] [-V] [-n PATH]
                       (-f FILE | -l FILE | -k FILE | -r FILE) [-o FILE]
                       [-e OUTPUT_TYPE] [-c CONTROLS_NUMBER] [-s SCORING]
                       [-y NUMBER] [-m INT] [-x TAXID] [-i TAXID] [-a]
                       [-z NUMBER] [-w INT] [-u OPTION] [-t] [--nokollapse]
                       [-g] [--sequential]
```
## Groups of options and flags

### Input
Define Recentrifuge input files and formats
```
  -n PATH, --nodespath PATH
                        path for the nodes information files (nodes.dmp and
                        names.dmp from NCBI) (default: ./taxdump)
  -f FILE, --file FILE  Centrifuge output files. If a single directory is
                        entered, every .out file inside will be taken as a
                        different sample. Multiple -f is available to include
                        several samples. (default: None)
  -l FILE, --lmat FILE  LMAT output dir or file prefix. If just "." is
                        entered, every subdirectory under the current
                        directory will be taken as a sample and scanned
                        looking for LMAT output files. Multiple -l is
                        available to include several samples. (default: None)
  -k FILE, --clark FILE
                        CLARK(S) output files. If a single directory is
                        entered, every .csv file inside will be taken as a
                        different sample. Multiple -k is available to include
                        several samples. (default: None)
  -r FILE, --report FILE
                        Centrifuge/Kraken report files (multiple -r is
                        available to include several samples) (default: None)
```
### Output
Related to the Recentrifuge output files

```
  -o FILE, --outhtml FILE
                        HTML output file (if not given, the filename will be
                        inferred from input files) (default: None)
  -e OUTPUT_TYPE, --excel OUTPUT_TYPE
                        type of excel report to be generated, and can be one
                        of ['FULL', 'CMPLXCRUNCHER'] (default: FULL)
```
### Tuning
Coarse tuning of algorithm parameters
```
  -c CONTROLS_NUMBER, --controls CONTROLS_NUMBER
                        this number of first samples will be treated as
                        negative controls; default is no controls (default: 0)
  -s SCORING, --scoring SCORING
                        type of scoring to be applied, and can be one of
                        ['SHEL', 'LENGTH', 'LOGLENGTH', 'NORMA', 'LMAT',
                        'CLARK_C', 'CLARK_G'] (default: SHEL)
  -y NUMBER, --minscore NUMBER
                        minimum score/confidence of the classification of a
                        read to pass the quality filter; all pass by default
                        (default: None)
  -m INT, --mintaxa INT
                        minimum taxa to avoid collapsing one level to the
                        parent one (default: 10)
  -x TAXID, --exclude TAXID
                        NCBI taxid code to exclude a taxon and all underneath
                        (multiple -x is available to exclude several taxid)
                        (default: [])
  -i TAXID, --include TAXID
                        NCBI taxid code to include a taxon and all underneath
                        (multiple -i is available to include several taxid);
                        by default, all the taxa are considered for inclusion
                        (default: [])
  -a, --avoidcross      avoid cross analysis (default: False)
```
### Fine tuning
Fine tuning of algorithm parameters
```
  -z NUMBER, --ctrlminscore NUMBER
                        minimum score/confidence of the classification of a
                        read in control samples to pass the quality filter; if
                        defaults to "minscore" (default: None)
  -w INT, --ctrlmintaxa INT
                        minimum taxa to avoid collapsing one level to the
                        parent one in control samples; it defaults to
                        "mintaxa" (default: None)
  -u OPTION, --summary OPTION
                        select to "add" summary samples to other samples, or
                        to "only" show summary samples or to "avoid" summaries
                        at all (default: add)
  -t, --takeoutroot     remove counts directly assigned to the "root" level
                        (default: False)
  --nokollapse          show the "cellular organisms" taxon (default: False)
```
### Advanced:
Advanced modes of running
```
  -g, --debug           increase output verbosity and perform additional
                        checks (default: False)
  --sequential          deactivate parallel processing (default: False)
```
### Other
Other useful arguments
```
  -h, --help            show the help message and exit
  -V, --version         show program's version number and exit
```