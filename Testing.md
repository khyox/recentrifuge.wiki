## Introduction
The test dataset included with Recentrifuge is designed to efficiently check and challenge various algorithms in the code, such as the robust contamination removal and the comparative metagenomics analysis. This dataset will also trigger crossover contamination detection and removal. The results of the testing are straightforwardly interpreted. We encourage you to play with this procedure as we consider it is a good approach to get a deep insight into Recentrifuge's novel methods. Additionally, these steps are also useful for preparing lists of known contaminants (like a list of laboratory contaminants) for Recentrifuge to be aware.

## Step-by-step procedure
### Prerequisites
Let's start taking for granted that you have installed the code in `~/recentrifuge`, you have already used `retaxdump` to populate `./taxdump` and now you would like to test Recentrifuge. We will use `remock` to generate the test samples with desired taxa and abundances, as previously determined.

### Executing Remock
`Remock` works in two separate modes of input and two distinct modes of generating datasets, for a total of four different combined modes. The inputs could be either a text file per sample belonging to the dataset or an excel with the complete information for the dataset. The generation of the dataset can be with a random score or based on a specific file (a Centrifuge output file). Now, we will detail the two modes of `remock` covering random score generation. The test dataset is available as both text files and excel so that either option should work to perform this step of the testing.

#### A text file per sample
In this example, `remock` will read the taxa and abundances from a collection of text files and use a random score generated with a minimum hit length (MHL) of 35. The text files should have an NCBI taxid, one per line, and its absolute abundance (counts) separated from the taxid by a tabulator. Comments are allowed with `#` at the beginning of the line. The following is an example of the beginning of a real file:

```
# CONTROL 1 MOCK LAYOUT FILE
# Homo sapiens
9606	600
# Cutibacterium acnes
1747	250
# E. coli
562	50
# Zea mays
4577	25
# Triticum aestivum
4565	3
```
The name of these files could be given to `remock` on a one-by-one basis, but for complex samples, it is more convenient just to pass a directory name to `remock`; `remock` will read all the `*.mck` files in the directory and generate the correspondent `*.out` (Centrifuge output) files. We will use the latter approach, and issue:

```
~/recentrifuge/remock.py -m ~/recentrifuge/test/ -r 35 -g
``` 
After loading the NCBI nodes and names files and populating internal data structures, `remock` will list and load the different mock files found in the directory provided after the `-m` argument. With the debugging `-g` argument in the command line, for each file, `remock` will write to the console details about the data loaded:
```
Processing /Users/martijm/local/recentrifuge/test/ctrl1.mck file:
600 	reads for taxid	 9606 	( Homo sapiens )
250 	reads for taxid	 1747 	( Cutibacterium acnes )
50 	reads for taxid	 562 	( Escherichia coli )
25 	reads for taxid	 4577 	( Zea mays )
(...)
Generating /Users/martijm/local/recentrifuge/test/ctrl1.out file... 1000 reads OK!
```

#### An excel with all the samples
In this case, `remock` will read the taxa and abundances from an excel file and also use a random score generated with a minimum hit length (MHL) of 35. The excel file has a first row with the labels of the samples. The first column is merely informative, and its label should be `RECENTRIFUGE MOCK`. The second column contains the different taxids, and its label is `TAXID`. The last row is discarded and could contain useful info for the validation, such as the accumulated absolute frequencies per sample. This required format is more clear with a real example:

[[https://github.com/khyox/rcf-aux/blob/master/remock_excel.gif|alt=excel with remock data]]

In this case, to ease the testing, the background colors of each taxon are related to the colors used in the debugging messages of the robust contamination removal algorithm. The name of the excel files is passed to `remock` using the `-x` argument:

```
~/recentrifuge/remock.py -x ~/recentrifuge/test/mock.xlsx -r 35 -g
```
Again, after loading the NCBI nodes and names files and populating internal data structures, since the debugging `-g` argument is present in the command line, `remock` will detail the data loaded:
```
          ctrl1  ctrl2  ctrl3  smpl1  smpl2  smpl3  smpl4
TAXID
9606      8650   6000   8650   3400   2800   1800   2000
1747        50   2800      5   1000   1000   1000   1000
9598       100     11     50    500    500    500    500
562         50     50     50    500    500    500    500
(...)
1         1000   1000   1000   1000   1000   1000   1000
Generating /Users/martijm/local/recentrifuge/test/ctrl1.out file... 10000 reads OK!
Generating /Users/martijm/local/recentrifuge/test/ctrl2.out file... 10000 reads OK!
(...)
Generating /Users/martijm/local/recentrifuge/test/smpl4.out file... 10000 reads OK!
```
### Executing Recentrifuge