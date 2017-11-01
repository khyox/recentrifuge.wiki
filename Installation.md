## Overview
* Requirements: Python 3.6 is required. No modules beyond Python Standard Library ones are used by Recentrifuge, with the exception of _biopython_ for LMAT support and, optionally, _pandas_ for exporting results to Excel.
* Getting the code: just clone the repo.
* Getting the databases: in the cloning dir, execute `retaxdump.py`. It will download and unzip the required local databases from NCBI servers under the subdirectory `taxdump`.

## Details
Python version under 3.6 is no supported as Recentrifuge uses new syntax features of Python 3.6 like syntax for variable annotations ([PEP 526](https://www.python.org/dev/peps/pep-0526/)) and formatted string literals ([PEP 498](https://www.python.org/dev/peps/pep-0498/)). The syntax for type annotations was introduced in Python 3.5 ([PEP 484](https://www.python.org/dev/peps/pep-0484/)) but it is with Python 3.6 when it has achieved maturity for variable annotations. Powerful tools for [static type analysis](https://en.wikipedia.org/wiki/Static_program_analysis) in Python have evolved along with these standards. The development of Recentrifuge includes checks with [pylint](https://www.pylint.org/) and [mypy](http://www.mypy-lang.org). A code whose aim is to perform robust comparative metagenomic analysis is a very good candidate for robust coding.
