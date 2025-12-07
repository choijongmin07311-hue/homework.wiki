Welcome to the homework wiki!

### blast.py

[blast.py] is created for blasting nuclotide sequences. it automizes blasting process but does not save time because this code is made based on NCBI blast web searching. 

before running blast.py, we should install biopython and pandas

first,\
$ pip show pandas\
$ pip show biopython

to check if pandas and biopython is already installed

if pandas and biopython is not installed,\
$ pip install pandas\
$ pip install biopython

we have to make csv file that consists of two column "name" and "seq"

**running commend is**\
$ python blast.py [sequences].csv

or

$ python blast.py [sequences].csv --output_csv [results].csv

We can change [sequences] to the filename you want to run and [results] to the filename you want to use for the result file.
***
### blast_fasta.py

$ python blast_fasta.py [your_sequences].fasta
$ python blast_fasta.py your_sequences.fasta --output_csv my_results.csv

***
### blast_version2.py
$ python blast_fasta.py [your_sequences].fasta
$ python blast_fasta.py your_sequences.csv 
***

### confusion matrix.py
It just make two vectors(y_true, y_pred) and make confusion matrix result based on the vectors. I made it to use confusion matrix system later...

***
### hw1.py
I made it for filtering image. This code calculates mean and median value of image data.\
if value > mean -> 1
if value < mean ->-1

if value > median -> 1
if value < median -> -1

We can run it with\
$ python hw1.py <your_image_file_name>

We can get 3 pictures: original image, mean-based filtered image, median-based filtered image

***
### hw2-1.py
This is a convolution filter for time series data. first filter is a differencing filter and second filter is average filter.

$ python3 hw2-1.py example.csv