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

Next up: Quality Control. `In /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/rrobrech/`:

```
mkdir 1_longqc
cd 1_longqc
```

```
conda activate longqc_env
```

```
nano longqc.sh
```

```
python /sphinx_local/software/LongQC/longQC.py sampleqc \
-x pb-hifi \
-p 15 \
-d \ 
-o citrus_longqc \ 
../0_raw_data/microcitrus_australasica_nanopore.4.fastq


for f in *.fastq
do
    python /sphinx_local/software/LongQC/longQC.py sampleqc \
    -o ${f%%_m*}_output \ 
    -x pb-hifi \
    -p 15 \
    -d \ 
    $f 
done
```
conda deactivate
``` 
python /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10/1_longqc/LongQC/longQC.py sampleqc \
    -x ont-ligation \
    -p 10 \
    -d \
    -o microcitrus_australasica_nanopore.4_longqc_output \
    microcitrus_australasica_nanopore.4.fastq




```
scp rrobrech@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/rrobrech/1_longqc/'*html' .
```

python /sphinx_local/software/LongQC/longQC.py sampleqc -x pb-hifi -p 15 -d -o citrus_longqc ../0_raw_data/microcitrus_australasica_nanopore.4.fastq

Data in metaphorical hand, it was time to try out the first genome assembly software.

# Part 1: Flye

First step is to install Flye, create the environment, and activate it. To do that, I ran the following code:

```

conda install flye
conda create -n flye -c bioconda flye
conda activate flye
```

To run the assembler on the data, I used the following command:

```
flye --nano-raw microcitrus_australasica_nanopore.4.fastq --scaffold --out-dir ../2_assembly_flye --threads 10
```

This took a LONG time!

Next, I needed to look at the stats of this assembly. To do that, I first made a new folder for the next steps and made a symbolic link to the draft assembly:

```
cd ..
mkdir 2_flye_cleanup
cd 2_flye_cleanup
ln -s ../1_flye_assembly/00-assembly/*fasta .
```

I then loaded java and used bbmap to see the stats of the assembly:

```
spack load /wgx2dcw
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=draft_assembly.fasta \
> citrus_assembly_draft.stats.txt
```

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

```
mkdir 4_smartdenovo_assembly
cd 4_smartdenovo_assembly
```

```
/pickett_shared/software/smartdenovo/smartdenovo.pl -p citrus -c 20 microcitrus_australasica_nanopore.4.fastq > citrus.mak
make -f citrus.mak
```

```
cd ..
mkdir 5_smartdenovo_busco
cd 5_smartdenovo_busco
conda activate busco
busco -i ../4_smartdenovo_assembly/citrus.dmo.cns -m genome -l embryophyta -c 10 --out smartdenovo_assembly.BUSCO
conda deactivate
```