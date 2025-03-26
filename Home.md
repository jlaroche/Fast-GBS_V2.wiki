#*** Fast-GBS.v2***: An Analysis Toolkit for Genotyping-by-Sequencing data

---
# **Introduction** 

Genotyping-by-sequencing (GBS) is a rapid, flexible, low cost and robust genome-wide scanning method of multiplexed samples for large-scale molecular marker discovery and genotyping. These characteristics make GBS an excellent tool for many applications and research questions from conservation to functional genomics in both model non-model species with complex genomes or limited available resources. Continued improvement of GBS relies on a more comprehensive understanding of data analysis, missing data imputation challenges and an active after-development support. Here, we present *Fast-GBS.v2*, a comprehensive analysis tool set for GBS data analysis and missing data imputation. Figure 1, summarize the structure of Fast-GBS with a new step (missing data imputation) and seven new options and features integrated in Fast-GBS.v2.

**Figure 1**. Schematic representation of the skeleton of Fast-GBS pipeline, and new available options in Fast-GBS.v2.

![Scheme](images/Fast-GBS_v2.png)

---
### **Citing**
To cite Fast-GBS.v2:
Torkamaneh, D., Laroche, J., Boyle, B., & Belzile, F. (2019). Fast-GBS.v2: An Analysis Tool Set for Genotyping-by-Sequencing data (unpublished)

To cite Fast-GBS:
Torkamaneh, D., Laroche, J., Bastien, M., Abed, A., & Belzile, F. (2017). Fast-GBS: a new pipeline for the efficient and highly accurate calling of SNPs from genotyping-by-sequencing data. BMC bioinformatics, 18(1), 5. https://doi:10.1186/s12859-016-1431-9

To cite the quality of Fast-GBS:
Torkamaneh D, Laroche J, Belzile F (2016) Genome-Wide SNP Calling from Genotyping by Sequencing (GBS) Data: A Comparison of Seven Pipelines and Two Sequencing Technologies. PLoS ONE 11(8): e0161333. https://doi.org/10.1371/journal.pone.0161333

To cite the quality of missing data imputation:
Torkamaneh D, Belzile F (2015) Scanning and Filling: Ultra-Dense SNP Genotyping Combining Genotyping-By-Sequencing, SNP Array and Whole-Genome Resequencing Data. PLoS ONE 10(7): e0131533. https://doi.org/10.1371/journal.pone.0131533

To cite SRG Extractor:
Torkamaneh, D., Laroche, J., Rajcan, I., & Belzile, F. (2019). SRG extractor: a skinny reference genome approach for reduced-representation sequencing. Bioinformatics, btz043, https://doi.org/10.1093/bioinformatics/btz043

---
## **Dependencies**

In order to use *Fast-GBS*, you will need the following:

- Linux with [parallel](http://www.gnu.org/software/parallel/ installed )
- [python](https://www.python.org/) 2.7 or higher 
- [sabre](https://github.com/najoshi/sabre)
- [cutadapt](https://github.com/marcelm/cutadapt/)
- [bwa](https://github.com/lh3/bwa)
- [samtools](http://www.htslib.org/)
- [platypus](http://www.well.ox.ac.uk/platypus)
- [vcf python module](https://github.com/jamescasbon/PyVCF)
- [vcftools](http://vcftools.sourceforge.net/man_latest.html)
- [SRG Extractor](https://bitbucket.org/jerlar73/srg-extractor/)
- [beagle](https://faculty.washington.edu/browning/beagle/b4_1.html)
- fastgbs_V2.sh (this distribution)
- parameters_V2.txt (this distribution)
- makeDir_V2.sh (this distribution)
- makeBarcodeSabre_V2.py (this distribution)
- count_nbseq_V2.sh (this distribution)
- vcf2txt.py (this distribution)
- txt2unix.sh (this distribution)

---
# **Glossary**

This section will help the users to better understand the terms used throughout the pipeline and properly prepare the required files to run *Fast-GBS.v2*.

## **Using Fast-GBS_V2**

The main steps in using Fast-GBS_V2 are:

- Create `mkdir` or go to `cd` the directory in which you wish to perform the analysis and store results

- Download ***Fast-GBS.v2*** using `git clone`

		git clone https://jerlar73@bitbucket.org/jerlar73/fast-gbs_v2.git

- Enter into `fastgbs_v2` directory

- Run the script `./makeDir.sh` that will create the following sub-directories:

		refgenome
		data
		barcodes 
		results 
		reject 
	
- Prepare the reference genome (detailed in the *Preparation of the reference genome* section) and place it in the `refgenome` directory
- Prepare the barcode files (detailed in the *Preparation of the barcode files* section) and place them in the `barcodes` directory
- Prepare the data (detailed in the *Preparation of the sequence data* section) and place these in the `data` directory
- Prepare the parameters file (detailed in the *Preparation of the parameter file* section)
- Run the script `fastgbs_v2.sh`

---
### **Quality control**
The [fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) software is not included in the pipeline but it is strongly recommended to perform a quality check on your sequence files with it before starting Fast-GBS.

---
### **Preparation of the reference genome**

In GBS data analysis you can use Complete Reference Genome (CRG) or Skinny Reference Genome (SRG) created by [SRG Extractor](https://bitbucket.org/jerlar73/srg-extractor) (for detailed description of SRG see [paper](https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btz043/5298306) and [source codes](https://bitbucket.org/jerlar73/srg-extractor)) 

Move your reference genome file (CRG or SRG) in the `refgenome` directory and index it with the command:  

	bwa index -a bwtsw refgenome.fasta

The .fai file isn't created as part of "bwa index."  To create it, run the following command:  

	samtools faidx refgenome.fasta

This will create a file named refgenome.fasta.fai.

---
### **Preparation of the sequence data**

Move your sequence files `fastq` in the `data` directory. Each file must be in the following format:

Paired-end reads:

        FLOWCELL_LANE#_R1.fq.gz
        FLOWCELL_LANE#_R2.fq.gz

Single-end reads:

        FLOWCELL_LANE#.fq.gz

FLOWCELL: Sequencing batch. Originally can have up to 8 lanes

LANES: Each Lane includes sequences of multiplexed DNA samples. Several lanes can be associated to a FLOWCELL.

Suppose you want to analyse 6 sequence files `fastq` from 3 different FLOWCELLS (HADES, HOMER and ULYSSE)
and each FLOWCELL has 2 LANES like:  

HADES: LANES 1 & 2  
HOMER: LANES 3 & 4  
ULYSSE: LANES 5 & 6  

You will have to name your files in this way:  

	HADES_1.fq.gz  
	HADES_2.fq.gz  
	HOMER_3.fq.gz  
	HOMER_4.fq.gz  
	ULYSSE_5.fq.gz  
	ULYSSE_6.fq.gz  
In this example the reads are single-end. For PE reads you will have the same naming format plus R1 and R2 after LANE number.

**It is important to keep the extension .fq.gz because, for simplicity, it is hardcoded in the pipeline.**

---
### **Preparation of the barcode files**  

You can use any spreadsheet software (openOffice, Excel) to format your barcodes files.
If you do so, save the active sheet in text (.txt) format with tab separated columns.

The barcode file should be like:  

	CTATTA		BC01
	TAACGA		BC02
	CGTGTGGTB	BC03

Format all your barcode files in the same manner, in a tab-separated column. Move these files in the `barcodes` directory.
It is possible that formatting (the carriage return) is not recognized by Unix system. 
To convert your file in ASCII, use the script txt2unix.sh available in this distribution:  

	./txt2unix.sh your_barcodes_file > new_barcodes_file

Continuing with the same example as above, you have to create one barcode file per each sequence file and name them as `fastq` files. See example below:  

	barcodes_HADES_1
	barcodes_HADES_2
	barcodes_HOMER_3
	barcodes_HOMER_4
	barcodes_ULYSSE_5
	barcodes_ULYSSE_6 

**Do not put any extension, like .txt, to the filenames.**

Warning: Do not use special characters (such as: * / \ | $ " etc.) in the names given to your samples in the barcode file. These may cause sabre to crash.
  
The script `makeBarcodeSabre.py` will be called by the pipeline fastgbs.v2.sh and will create required file for `sabre`. The new barcode file will be created in the `data` directory and will have the following format:  

	CTATTA HADES_1_BC01.fq
	TAACGA HADES_1_BC02.fq
	CGTGTGGT HADES_1_BC03.fq

---
### **Preparation of the parameters file**

Parameter file is text file including all information related to GBS experiment and required data to run **Fast-GBS_V2**

Below is an example of parameter file included in Fast-GBS pipeline. Here we separated each section with a description:  


1- Naming log file, FLOWCELL and LANES. This part is been detailed in the *Preparation of the sequence data section*
***
```shell
	; NAME OF FILE CONTAINING LOGS
	LOGFILE=logfile_fastgbs.log

	; FLOWCELL INFORMATION 
	FLOWCELL=HADES HOMER ULYSSE

	; LANES INFORMATION
	HADES_LANES=1 2
	HOMER_LANES=3 4
	ULYSSE_LANES=5 6
	
```
***
2- The parameters used in Fast-GBS pipeline is different for each sequencing technology and sequence types (single- or paired-end). Please select the right technology and sequence type.
  
```shell

	; SEQUENCING TECHNOLOGY: ILLUMINA IONTORRENT
	TECHNOLOGY=ILLUMINA
	
	; SEQUENCE TYPE: SE (Single End) or PE (Paired Ends)
	SEQTYPE=SE
	
```
***
3- Define the reference genome. The name should be exactly the same. If you want to use SRG please visit [here](https://bitbucket.org/jerlar73/srg-extractor/src/master/). This part is been detailed in the *Preparation of the reference genome section*.

```shell
	; NAME OF THE REFERENCE GENOME FILES
	REFGEN=Gmax_275_v2.0.fa
```
***
4- You should get the adaptor recognition sequence from your sequencing service platform. This sequence here is for Illumina and used by [IBIS](http://www.ibis.ulaval.ca/en/services-2/genomic-analysis-platform/) 

```shell
	; SEQUENCE USED FOR ADAPTOR RECOGNITION (THE COMPLETE ADAPTOR SEQUENCE IS
	; AGATCGGAAGAGCGGG)
	ADAPFOR=AGATCGGAA

	; IF PAIRED END READS, ADD ADAPTER SEQUENCE IN REVERSE SEQUENCE (R2)
	ADAPREV=AGATCGGAA

```
***
5- Sequencing reads length are different based on different technology, also dimers are short reads. Here you define the minimum length of the reads for mapping and variant calling.

```shell
	; MINIMUM READ LENGTH TO KEEP
	READLEN=50
```
***

6- To increase the speed of analysis, Fast-GBS can be ran in parallel mode. Based on your PC or server please define the right number of CPUs that you have access to.
 
```shell

	; NUMBER OF PARALLEL PROCESS FOR BWA
	BWAPAR=2

	; NUMBER OF THREAD FOR EACH BWA PROCESS
	BWATHR=4

	; MAXIMUM NUMBER OF CORES THAT COULD BE ALLOWED BY YOUR COMPUTER FOR THIS ANALYSIS
	; SHOULD BE EQUAL TO: BWAPAR X BWATHR
	NBCOR=8
```
***

7- If you want to move the missing samples into a new directory and remove them from the following process select YES.

```shell

	; OPTION TO MOVE SAMPLES WITH LESS THAN 10% THE AVERAGE NUMBER OF SAMPLES IN THE POOL: YES or NO
	MVSAMPLES=YES
```
***
8- To save disk space you can ask Fast-GBS to remove intermediate files. When you activate this option (YES) please select the files you wished to be removed.

```shell


	; OPTION TO SAVE DISK SPACE; DELETE INTERMEDIARY FILES: NO or YES
	DELFILES=NO
	LIST=*.fq *.sam *.temp.bam *.unknown.barcodes
```
***
9- This is the list of samples which will be used for variant calling. Please keep it as default (List_bam) unless you change the name of this file in results directory. 

```shell

	; NAME OF FILE CONTAINING LIST OF S1.BAM FILE FOR PLATYPUS ANALYSIS 
	BAMLIST=List_bam
```
***
10- If you want to call variant from a database write the name VCF file desired to be used. Either write None.

```shell

	; VARIANT CALING FROM A DATABASE: None or the name of a vcf file
	SOURCE=file_option.vcf
```
***

11- You can here define the minimum depth of coverage for variant calling.

```shell

	; FOR PLATYPUS: Minimum number of supporting reads required before a
	; variant candidate will be considered (equivalent to minDP in vcftools)
	MINREADS=2

```
***
12- Name log file for variant calling step.
```shell

	; PLATYPUS LOGFILE
	LOGPLAT=FastGBS_platypus_log.txt
```
***

13- Name your result VCF file name

```shell

	; PLATYPUS OUTPUT VCF FILE
	OUTPLAT=FastGBS_platypus
```
***

14- Filtering steps
```shell


	;PROPORTION OF MISSING DATA (0 to 1 (no missing data)) AND AND MAF (minimum allele frequency, 0 to 1)
	MAX-MISSING=0.2
	MAF=0.01
	
```
***

15- Imputation of missing data. Select YES if you want missing data imputed right after variant calling. Missing data imputation will be done by [Beagle](https://faculty.washington.edu/browning/beagle/b4_1.html). Be sure it is installed and it is available in the PATH. 

```shell
	; MISSING DATA IMPUTATION: NO or YES
	IMPUTATION=YES

```
***

**Verify the information in the file `parameters.txt`. If necessary, change the value given to the variables. 
It is very important not to change the words in capital letters (before the sign =).**
If you do this, you will get an error message because the pipeline will not find that variable. **Respect what is an integer and a string.**

---

## **Running Fast-GBS_V2**

To run the pipeline, just enter the command:

```./fastgbs_V2.sh parameters.txt```

---
### **The Fast-GBS steps**

Initially, the software check:  

 1. if all variables have a value in the parameter file  
 2. if a checkpoint file exists.  

Then, it proceeds with the 9 main steps:  

 1. Production of specific barcodes files with the script makeBarcodeSabre.py  
 2. Demultiplex samples with the software sabre  
 3. Removing adaptor with cutadapt  
 4. Alignment of reads with BWA-MEM  
 5. Convert sam files into bam files with samtools  
 6. Sort bam files with samtools  
 7. Index bam files with samtools  
 8. Production of the file containing the list of bam files to be process by platypus  
 9. Search the variants with platypus
 10. Missing data imputation

---
## Checkpoint file

After each step that completes correctly (exit code 0), the name of the step is written in the checkpoint file.
The name of this file is the name of your parameters file added to: checkpoint_  
You can see an full example in the file checkpoint_var.txt: 

```
BARCODES
SABRE
CUTADAP
ALIGN
SAM2BAM
SORTBAM
INDEXBAM
BAMLIST
PLATYPUS
SUMMARY
IMPUTATION

```

Once a step name is written in the checkpoint file, it means that if you want to run the pipeline again, this step will be pass. In the same way, if you want to avoid some steps, for example you want to do the first steps and check for the results before continuing, you can write the steps name that you don't want to do in the checkpoint file then pipeline will escape or stop on that steps.  

---
# **Supplementary information**

## Values of some variables in the pipeline  

The parameter file allows the user to change the value of certain variables in the pipeline. However, the list of variables in the parameter file is far from exhaustive. It is therefore important to consider that several parameters of the software used in this pipeline, are hard-coded. We made this choice to make life easier for less experienced users. In line with this philosophy, when the user chooses the ILLUMINA technology in the parameter file, values are automatically given to the following variables in Platypus:  

```
--genIndels=1  
--minMapQual=20  
--minBaseQual=20  
```

When the IONTORRENT technology is chosen:  

```
--genIndels=0  
--minMapQual=10  
--minBaseQual=10  
```

These platypus options are hardcoded in the pipeline:

```  
--maxHaplotypes: 70  
--originalMaxHaplotypes: 70  
--minFlank: 3  
--maxVariants: 10  
--badReadsWindow: 5  
--largeWindows: 1  
--longHaps: 1  
--filterReadPairsWithSmallInserts: 0  
--minVarFreq: 0.002  
--assembleBrokenPairs: 1  
```
However, advanced users can easily edit the fastgbs_v2.sh code and insert the values of their choice.

---
## [Platypus](http://www.well.ox.ac.uk/platypus)  

A common problem that can occur with Platypus is where the system says it can not find a file (BAM) in the sample list to use. This problem is caused by the variable that defines the number of files that can be opened simultaneously. To get the current value used by the system, run the command `ulimit -a`. This value can be of 1024.  
To avoid this problem, we must consider the number of CPUs you give to platypus and the number of samples (bam file) you want to analyze. The number of files that must be opened simultaneously be: CPU X Nb Nb samples.  
The number of CPUs determine the number of genomic regions analyzed simultaneously. For each analyzed genomic region, all bam files must be opened by the program. For example, if you have 180 samples and you give 10 CPUs, this is 1800 files to be opened simultaneously. If the limit of your OS is 1024, you will get an error message. In this case you can give 1024/180 = 5.6, so 5 CPUs. If you can raise the limit 2048 (ulimit -n 2048) you can give 2048/180 = 11.4, 11 CPUs.  

To change the limit, enter this command:  

`ulimit -S -n 5120`

---
### Check your files!

Before running [BWA](https://github.com/lh3/bwa) (aligning your reads against a reference genome), we strongly recommend you to count the number of reads in each sample file. Depending on the genome size, the enzyme(s), the sequencing technology and the number of barcodes used, you should have an basic idea on know how much reads you should expect for each sample. If the yield is low and it is not what you may expect,you can ask the sequencing platform to make a new run.  
When you have all your samples demultiplexed, you can run this script to count the number of reads:  
```
#!/bin/bash
cd data
			for i in $(ls *.fq)
			do
				echo $i >> stat_fq_temp.txt
				cat $i | echo $(($(wc -l)/4)) >> stat_fq_temp.txt
			done
perl -pe 's/fq\n/fq\t/' stat_fq_temp.txt > ../control_quality/stat_fq.txt

rm *_temp.txt
```
It's up to you to determine a threshold for the number of reads accepted. It depends on the length distribution
among all your samples. In an nearly ideal situation, you will see the number of reads dropping drastically for a few samples.
As a rule of thumb, you can remove samples containing less than 1 or 2% of the number of reads for the sample that contains the maximum.  

To count the number of reads that map or unmap on your reference genome, you can run this scripts:  
```
#!/bin/bash
cd data
			for i in $(ls *.sort.bam)
			do
				echo $i >> stat_mapped_temp.txt
				echo $i >> stat_unmapped_temp.txt
				map=$(samtools view -F4 -c $i)
				unmap=$(samtools view -f4 -c $i)
				echo $map >> stat_mapped_temp.txt
				echo $unmap >> stat_unmapped_temp.txt
			done
perl -pe 's/bam\n/bam\t/' stat_mapped_temp.txt > ../control_quality/stat_mapped.txt
perl -pe 's/bam\n/bam\t/' stat_unmapped_temp.txt > ../control_quality/stat_unmapped.txt

rm *_temp.txt
```
---
### Save your disk space by removing temporary files

During the process, several temporary files are created. If you have a lot of samples, these files can take up a lot of disk space.
When you are ready to do the platypus step, you can delete these files. They have the following extensions:  
```
.fq
.unknown.barcodes
.fastq
.sam
.temp.bam
```
You can also keep the .fq files to avoid running the demultiplexing step again.  

---
### Working on your vcf file

When the Platypus step step is completed, you may want to filter out some loci. Here is an example of [vcftools](http://vcftools.sourceforge.net/man_latest.html) command we used before using Beagle to impute the missing data:  
```
vcftools --vcf your_platypus_file.vcf --remove-filtered-all --max-missing 0.2 --remove-indels --mac 1 --min-alleles 2 --max-alleles 2 --recode --out your_platypus_file
```

See the vcftools documentation [page](http://vcftools.sourceforge.net/man_latest.html) to learn more about the options of this command.  

Also, you may want interested to produce a text file that you can import in your prefered spreadsheat creator software:  
```
cd results
grep "#CHROM" your_platypus_file.vcf > vcf_header
../vcf2txt.py your_platypus_file.vcf
```
---
## Known bugs or unwanted behavior of some softwares

The cutadapt software may end with code 1 because it produces multiple warnings of this kind:   
```
WARNING:
    One or more of your adapter sequences may be incomplete.
    Please see the detailed output above.
```
This is not an error, just a warning but the exit code is 1 which is usually used in case of real error.
But, Fast-GBS catch the exit code to see if it should end (code 1) or continue (code 0).
In this case, the exit code 1 cause Fast-GBS to produce this message and quit :  
```
!!! There is a problem in the cutadapt step
```
Just check in the log file to see what happen during the cutadapt step. If all the samples were processed, you can be confident that there is no errors because if a major error happen, the software stop. Habitually, this will happen for a specific sample. If you conclude that there is no problem, you can add manually the name **CUTADAP** in your checkpoint file and relaunch the pipeline.

---
# Workshops

[Fast-GBS Workshop](https://github.com/jlaroche/Fast-GBS_V2/tree/master/Fast-GBS_Workshop)

[NGS Data Workshop](https://github.com/jlaroche/Fast-GBS_V2/tree/master/NGS_Data_Workshop)

---
## License

Fast-GBS is licensed under the GNU General Public Licence version 3 (GPL3). See
the LICENCE file for more details.