Welcome to the homework wiki!

### [blast.py]

[blast.py] is created for blasting nuclotide sequences. it automizes blasting process but does not save time because this code is made based on NCBI blast web searching. 
***
before running blast.py, we should install biopython and pandas

first,
> $ pip show pandas
> $ pip show biopython
to check if pandas and biopython is already installed

if pandas and biopython is not installed, 
> $ pip install pandas
> $ pip install biopython

***
we have to make csv file that consists of two column "name" and "seq"

***

**running commend is**
> $ python blast.py [sequences].csv
or
> $ python blast.py [sequences].csv --output_csv [results].csv

We can change [sequences] for the filename you want to run and [results] for the filename you want to use for the result file.

