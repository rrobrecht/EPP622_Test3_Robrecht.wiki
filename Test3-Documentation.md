For this test, I am choosing to do option 1 as most sequencing data I will gather in my research will require genome assembly. To begin, I created a folder for myself in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/`:

```
mkdir rrobrech
cd rrobrech
```

Here, I created a directory for the data, then created a symbolic link to that data in the directory:

```
mkdir 0_raw_data
cd 0_raw_data
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq .
```

To count the number of reads in the above file, I used the following command:

```
expr $(cat microcitrus_australasica_nanopore.4.fastq | wc -l) / 4
```

The result was `253650`.

Data in metaphorical hand, it was time to try out the first genome assembly software.

# Part 1: Flye

First step is to install Flye, create the environment, and activate it. To do that, I ran the following code:

```

conda install flye
conda create -n flye -c bioconda flye
conda activate flye
```

In `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/rrobrech/`:

```
mkdir 1_flye_assembly
```

To run the assembler on the data, I used the following command:

```
flye --nano-raw \
microcitrus_australasica_nanopore.4.fastq \
--scaffold --out-dir ../1_flye_assembly
```