## Introduction
The test dataset included with Recentrifuge is designed to efficiently check and challenge diverse algorithms in the code, such as the robust contamination removal and the metagenomics comparative analysis. This dataset will also trigger crossover contamination detection and removal. The results of the testing are straightforwardly interpreted. We encourage you to play with this procedure as we consider it is a good approach to get a deep insight into Recentrifuge's novel methods. Additionally, these steps are also useful for preparing lists of known contaminants (like a list of laboratory contaminants) for Recentrifuge to be aware.

## Step-by-step procedure
### Prerequisites
Let's start taking for granted that you have installed the code in `~/recentrifuge`, you have already used `retaxdump` to populate `./taxdump` and now you would like to test Recentrifuge. We will use `remock` to generate the test samples with desired taxa and abundances, as previously determined.

### Remock
`Remock` works in two separate modes of input and two distinct modes of generating datasets, for a total of four different combined modes. The inputs could be either a text file per sample belonging to the dataset or an excel with the complete information for the dataset. The generation of the dataset can be with a random score or based on an explicit file (a Centrifuge output file). Now, we will detail the two modes of `remock` covering random score generation. The test dataset is available as both text files and excel so that either option should work to perform this step of the testing.

#### A text file per sample
In this example, `remock` will read the taxa and abundances from a collection of text files and use a random score generated with a minimum hit length (MHL) of 35. The text files should have a taxon and its absolute abundance (counts) separated by a tab, one per line. Comments are allowed with # at the beginning of the line. This is an example of the beginning of a file:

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
The name of these files could be given to `remock` on a one-by-one basis, but for complex samples, it is more convenient to just pass a directory name to `remock`; `remock` will read all the `*.mck` files in the directory and generate the correspondent `*.out` (Centrifuge output) files. We will use the latter approach, and issue:

```
~/recentrifuge/remock.py -m ~/recentrifuge/test/ -r 35 -g
``` 
#### An excel with all the samples
