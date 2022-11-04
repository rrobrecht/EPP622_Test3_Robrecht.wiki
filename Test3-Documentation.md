#Acquiring Data and QC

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

To run the assembler on the data, I used the following command in:

```
flye --nano-raw microcitrus_australasica_nanopore.4.fastq --scaffold --out-dir ../1_assembly_flye --threads 10
conda deactivate
```

The first argument, `--nano-raw` specifies what type of data that `.fastq` file is. In this case, it's data from a nanopore sequencer with a high error rate. `--scaffold` specifies that this assembly should use scaffolds. `--out-dir` specifies the directory the results should output in. In this case, I'm creating a new dirrectory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/rrobrech` for the assembly. Finally, `--threads` specifies the number of threads.

This took a bit to run. Afterwards, I needed to get some stats on the assembly. To do this, I used bbmap:

```
spack load /wgx2dcw
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=assembly.fasta \
> flye_assembly.stats.txt
```

Using `cat`, I examined the assembly and took a screenshot, which can be found in the accompanying word document.

Next up, BUSCO. In `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/rrobrech/`:

```
mkdir 2_flye_BUSCO
cd 2_flye_BUSCO
```

Next, I activated BUSCO and ran it on the flye assembly.

```
conda activate busco
busco -i ../1_assembly_flye/assembly.fasta -m genome -l embryophyta -c 6 --out Citrus_assembly.BUSCO
conda deactivate
```

In this BUSCO, I specified that this was a genome with `-m` and specified the reference genome, embryophyta, with `-l`. 

I used 6 cores here instead of the 4 we used in the lab because the server wasn't too busy and I'm impatient. I found the BUSCO scores in a file, `short_summary.specific.embryophyta_odb10.Citrus_assembly.BUSCO.txt`, in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/rrobrech/2_flye_busco/Citrus_assembly.BUSCO`. I called that file with `cat` and took a screenshot for the Word doc.

# Part 2: Smartdenovo

Time for another assembler. To start, in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/rrobrech`:

```
mkdir 3_smartdenovo_assembly
cd 3_smartdenovo_assembly
```

Smartdenovo is already installed on the server, so I called the program from where it's installed with this code:

```
/pickett_shared/software/smartdenovo/smartdenovo.pl -p citrus -c 20 microcitrus_australasica_nanopore.4.fastq > citrus.mak
make -f citrus.mak
```

The first line of code creates a file that the second line of code runs. The `-p` flag names all of the outputs files (I chose citrus due to the fact that these sequences are from a citrus plant), and the -c flag specifies the number of cores.

The completed assembly was found in `citrus.dmo.cns`. This was confusing for me at first as I incorrectly assumed that the `.fa` file would have the assembly. In trying to use that, I created a sort of eternal BUSCO that only stopped running when the server auto-logged me out.

Using the CORRECT assembly file, I used bbmap for the stats:

```
spack load /wgx2dcw
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=citrus.dmo.cns \
> smartdenovo_assembly.stats.txt
```

Again, with `cat smartdenovo_assembly.stats.txt`, I called the file and took a screenshot.

On to the BUSCO!

Similar arguments to last time, except with the files from smartdenovo. Also, I used 10 cores because the server was practically dead when I ran it.

```
cd ..
mkdir 4_smartdenovo_busco
cd 4_smartdenovo_busco
conda activate busco
busco -i ../3_smartdenovo_assembly/citrus.dmo.cns -m genome -l embryophyta -c 10 --out smartdenovo_assembly.BUSCO
conda deactivate
```

After this completed, I called the `smartdenovo_assembly.BUSCO` file and took a screenshot. See the Word doc for the results!