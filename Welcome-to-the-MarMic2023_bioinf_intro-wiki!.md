# SCRIPTING AND SLURM

### Exercise 1:       
Write a bash script that allows you to create a new directory in your home folder. Inside that directory, there should be two text files. One text file contains your name and in the other text file, there is a little message you write about our lives today to be read by a person in 200 years from now. Also in the second text file, you have to add date and time manually. Furthermore, you add a command that will print the date and time every time when somebody runs the bash script.     
    
**Comment your script so you remember why you wrote it, what you wrote, and when you wrote it**.

Here are some tools/commands you might need:

`#!/bin/bash`
`nano`
`touch`
`mkdir`
`echo`
`>`
`>>`
`chmod`
`sh`

**Also, don't forget to go to GOOGLE for help - every now and then you will need to do it**
<br/><br/>
    
### Exercises 2 - this is all about looping:     
#### Exercise 2.1:    
In the following directory, you can find a bunch of fasta files. These are paired reads. R1 and R2 always belong together (paired-end sequencing). 
```   
cd /bioinf/courses/marmic-bioinf-intro/week1/loops-scripting-tutorial/
ls -ltrh
```

Now copy this directory into your home directory:

```
cp -r /bioinf/courses/marmic-bioinf-intro/week1/loops-scripting-tutorial/ ~ 

```

Create a new folder in your home directory and pull only the sequences starting with sequence5 in their name into that folder.   
<br/> 

#### Exercise 2.2:     
Count the headers in each file.   
<br/> 

#### Exercise 2.3:     
Now please write a bash script that will create individual directories for R1 and R2 and move the R1 files to R1 directory and the R2 files to R2 directory.    

Here are some tools/commands you might need:

`#!/bin/bash`
`mkdir`
`cp`
`mv`
`for`
`do`
`done`
<br/><br/>

### Exercise 3 - going on with looping to keep our folders tidy and nice
#### Exercise 3.1:
 
In the folder /bioinf/courses/marmic-bioinf-intro/week1/Illumina_raw you can find the following Illumina sequencing raw reads:
<img width="1044" alt="image" src="https://user-images.githubusercontent.com/95874560/212557966-08a13e04-c571-4585-bc58-ec6a887ceb86.png">

To make following work with these files easier, we would like to rename them. Since we are a bit lazy and doing that manually at some point with >50 files is just a big pain, we'd love to use a loop here. 

1. Please copy all files into a new folder ( `mkdir`) in your home directory. 
2. Relevant information of the name are the library and the R1/ R2. 
3. Please rename the reads in a way that we have the library name and the read direction in the filename. 

#### Exercise 3.2: 

Now, we would like to add the current date to the filename to make it easier to remember, when we worked with them.

Finally, our filenames should look similar to this one: 
<img width="803" alt="image" src="https://user-images.githubusercontent.com/95874560/212559860-96ca137a-b6b5-4d4a-9f17-307e3f17c0ee.png">


### Exercise 4:   
High performance computing servers (HPCs) often have very strict policies about data storage. For them, it is expensive to store and back up a lot of data. Computation is much cheaper these days than storage. It is recommended that you create a working directory for each job you are running. You will do all your calculations in that temporary directory, download the relevant results, and then delete all the rest. To enforce this practice, IT or server managers will delete all your files when they reach a specific age.    

If you want to protect your data from getting old, you can apply the following life hack:    
Touch all the files in your working directory to keep them young. Additionally, you need to recursively go into all the downstream directories too and touch all the files there as well.    

Please write this life hack.

Here are some tools/commands you might need:    
`find`
`touch`
`.` 
<br/><br/>   


### SLURM Exercise:    
Now it is time for you to write a slurm script and submit it to our smallmem machines here in Bremen!!!
Set up your slurm script in nano and name it "filtering.sh".    
Jour job name is "filtering".    
You want to use the basic partition.    
You are allocating 8 CPUs per task and 1GB of memory.    
Please also remember to name an output file and an error file for the standard output.    
Inside your script, you load your filtering module.    
On the next line in the nano script, you can run the command for sequence filtering with default parameters.  
<br/>

### Advanced SLURM Exercise:    
How would you now run a separate job for all your fasta file pairs in /bioinf/courses/marmic-bioinf-intro/week1/Illumina_raw/ ???   
(Remember, each sample has an R1/R2 sequence pair.)    

Here are some tools/commands you might need:   
`loop (for .. in .. do ... done)`    
`nano`    
`#!/bin/bash`    
`#SBATCH`       
<br/><br/>

# BLAST

## Excercise 1

Copy this directory to your working directory

```
/bioinf/courses/marmic-bioinf-intro/week1/blast-tutorial
```

Look into the directory. There are 3 .fasta files in there:

```
ls -l
```

<img width="985" alt="image" src="https://user-images.githubusercontent.com/95874560/212649245-8ea8abf9-6805-43d4-8dae-65d99ab559fa.png">

There is also a .fa file in there.    
.fasta and .fa are both fasta files. Endings can be freely interchanged. You learned in the lecture this morning a little bit about common files formats in bioinformatics. .fa and .fasta can be AA or nucleotides. Here we work with nucleotide files (ATGC).

It is a short sequence, approximately 800bp long.

```
less random_sequence.fa
cat random_sequence.fa
```

We are going to blast the random sequence against a reference.    
Pick one of the three files that end with .fasta, they can be used as a first reference.    
Any fasta file can BTW be used as a reference database!    
To be used by the blast command, we need to index the references:

```
makeblastdb -in P23star_CONCOCT_Bin_26-contigs.fasta -out P23star_random_sequence_search -dbtype nucl -title “P23star_contigs” -parse_seqids
makeblastdb -in Mi3_METABAT_2-contigs.fasta -out Mi3_random_sequence_search -dbtype nucl -title “Mi3_contigs” -parse_seqids
makeblastdb -in Lottalein2_Lottalein2_nocov.2.fasta -out Lottalein2_random_sequence_search -dbtype nucl -title “Lottalein2_contigs” -parse_seqids
```

* in: the fasta file that will be used to build the reference database    
* out: a new name for the reference database    
* dbtype: what data you have (here we have nucleotides, it could also be AA)    
* title: name for the index files that will be created    
* parse_seqids: This flag indicates that the sequence IDs from the FASTA file should be included in the database so that they can be used in outputs as well as by other tools.    


Many new files were created:

```
ls -l
```

Now, we will blast our mysterious random sequence against the newly created database:

```
blastn -query random_sequence.fa -db P23star_random_sequence_search -max_target_seqs 6 -max_hsps 1 -evalue 1e-6 -outfmt "7 qseqid sseqid length q1 en slen qstart qend sstart send evalue" -out P23star_random_sequence_blastn_top6.txt -num_threads 4    
blastn -query random_sequence.fa -db Mi3_random_sequence_search -max_target_seqs 6 -max_hsps 1 -evalue 1e-6 -outfmt "7 qseqid sseqid length q1 en slen qstart qend sstart send evalue" -out Mi3_random_sequence_blastn_top6.txt -num_threads 4
```

* query: the sequence we are using to search    
* db: the reference database    
* max_target_seqs: how many hits we want to keep    
* max_hsps: only the best HSP per hit    
* evalue: 0.001 is very often used in the literature    
* outfmt: For the output we create a tab-separated output with comment lines creating columns for the query sequence ID, subject sequence ID, HSP alignment length, percentage identity of the alignment, subject sequence length, query sequence length, start and end positions in the query and subject, and the E value.    
* num_threads: we use four processors to speed up the computation    

Here is the query sequence:

>just_a_random_sequence
atggcactgcgtcaatgtgcaatctacggcaaaggtggtatcggcaagtctaccacgacc
cagaatctggtagcaggtcttgctgaactgggtaaaaaggtcatgatcgtcggctgcgat
cccaaggcggattccacccgtctgattctgcactccaaggcgcagaacaccatcatggag
atggctgccgaagcaggtaccgttgaggacctggagctggaagatgtgctgaaaaccggt
tacggcgatatcaagtgcgtcgagtccggcggtcccgagccgggtgtcggttgtgccggc
cgcggcgtcatcaccgccatcaacttcctggaagaagagggcgcctatgaagacgacctc
gacttcgtcttctacgacgtgctgggtgacgttgtttgcggtggctttgcgatgcccatc
cgcgagaacaaggcccaggagatctacatcgtcgtatccggtgagatgatggccatgtat
gccgccaacaacatctccaagggtatcgtgaagtacgccaactccggcggcgtgcgtctt
gccggcctgatctgtaactcccgtaacaccgatcgtgaagatgagctgattgaagcgctg
gctgccaagctgggtacccagatggtccacttcgttccccgcgataacgcggtacagcgt
gctgagattcgccgtatgacagtgatcgagtacgacccgactcacaagcaggccgatgag
tatcgtaccctggcgcagaaggtcatcgacaacaagatgttggttatcccagagccctgc
accatggatgagctggaagacctgctcatggagttcggcatcatggaagaggaagacgag
agcatcgtcggccagaccgcggctgccgaagcctga    

Here are two of my outputs from the first blastn command:

> BLASTN 2.8.1+
Query: just_a_random_sequence
Database: P23star_random_sequence_search
Fields: query id, subject id, alignment length, subject length, q. start, q. end, s. start, s. end, evalue
1 hits found
just_a_random_sequence	c_000000000002	876	213522	1	876	44352	43477	0.0
BLAST processed 1 queries
>

Why do you think the second blast did not result in any hits?

>BLASTN 2.8.1+
Query: just_a_random_sequence
Database: Mi3_random_sequence_search
0 hits found
BLAST processed 1 queries
>


## Excercise 2

And now I want them to blastn the query sequence against the newly installed NCBI reference from Markus!

*Sadly, we did not manage to download an NCBI nucleotide database for this course. Fortunately, we do have a NCBI amino acid database already installed.*    

Go to `blast-tutorial/aa`    
Here you will find the mysterious nucleotide sequence from your previous exercise. We translated it into an amino acid sequence for you.       
<br/>
Using the handout from the lecture "MarMic_blast_lecture_and_exercises_LGEW_20230115" find out to which gene your misterious sequence corresponds. To do this, blast this sequence against the full NCBI protein database in `/bioinf/databases/ncbi/nr-20170215`.     
<br/><br/>
Hint: to speed up the process, you need to reduce the number of maximum target sequences to 6, the number of HSPS to 3, and you can set a low e-value. Don't forget to pipe to output into a terminal that it does not get lost in the standard output of the terminal.   
<br/> 
Tip: You can use a loop to target all reference databases (nr.00, nr.01, etc.), or do it once against the file containing the full database (nr) in /bioinf/databases/ncbi/nr-20170215     
<br/>

# ALIGNMENT AND TREES

## 1. Get the data 

In your home (or your preferred directory), create a directory to start playing around with trees :)

```
cd ~ #go to home directory
mkdir tree-tutorial #create directory for this tutorial
cd tree-tutorial #enter new directory
````
Copy the input directory with the selected sequences that we chose for you

```
cp -r /bioinf/courses/marmic-bioinf-intro/week1/tree-tutorial/input .
ls -R #check that the directory and files were copied correctly
```

You should see three fasta (`.fna`) files in the `input` directory: a set of RecA sequences, a set of SoxB sequences, and a set of 16S sequences. These were extracted from a set of MAGs of lucinid clam symbionts.

## 2. Align the sequences

Now you are going to align these sequences, trying to keep your output organized:

```
mkdir output #create a directory for storing your outputs
mkdir output/align #create a directory inside the output directory to store your alignments

mafft --maxiterate 1000 --localpair --thread 4 input/soxb_extraction.fna > output/align/soxb_mafft_aligned.fa #align the SoxB sequences
mafft --maxiterate 1000 --localpair --thread 4 input/reca_extraction.fna > output/align/reca_mafft_aligned.fa #align the RecA sequences
mafft --maxiterate 1000 --localpair --thread 4 input/16s_extraction.fna > output/align/16s_mafft_aligned.fa #align the 16S rDNA sequences
```

Visualize your alignments in Aliview

```
aliview output/align/soxb_mafft_aligned.fa output/align/reca_mafft_aligned.fa output/align/16s_mafft_aligned.fa
```
Let's discuss:
* How do the different alignments look? Try to describe them.
* How do the alignments differ? What could be the biological mechanism behind the differences?*
* Which alignment do you think will produce a better tree and why?  *

## 3. Infer and visualize the trees

It is time to infer the trees :) We are going to infer a maximum likelihood tree for each one of the alignments you just obtained. 

```
mkdir output/iqtree

#try to write a loop instead of using these commands:
iqtree -s output/align/soxb_mafft_aligned.fa -m MFP -bb 1000 -nt 4
iqtree -s output/align/reca_mafft_aligned.fa -m MFP -bb 1000 -nt 4
iqtree -s output/align/16s_mafft_aligned.fa -m MFP -bb 1000 -nt 4

mv output/align/*fa.* output/iqtree #move the iqtree output to iqtree directory
```
Now let's take a look at the output. First, go to the directory where we moved all the iqtree output, and look which files you got:

```
cd output/iqtree
ls
```

You should have several files for each alignment. (How do you count how many files you have for each alignment?)

* Chose one of the three gene trees (16s, soxb or reca):
  * Skim through the `.treefile` and `.iqtree` files of the gene you chose (use `cat` , `nano` , `less` , etc) 
    * What can you find in each file? Tip: take a look at the [iqtree manual](http://www.iqtree.org/doc/Tutorial)
    * What is Newick format?
    * Which substitution model did iqtree choose for the alignment you chose? A little tip [here](http://www.iqtree.org/doc/Substitution-Models)

Now for the moment of truth: 
1. Go to [iTol](https://itol.embl.de/)
2. Create an account
3. Go to My Trees

<img width="801" alt="image" src="https://user-images.githubusercontent.com/57356919/211574330-a149ac4b-9cec-431e-9758-4a45c50c0a38.png">

4. Upload your `.trefile`s (Tree Upload > Select files to upload)

<img width="445" alt="image" src="https://user-images.githubusercontent.com/57356919/211574971-adc66d06-7485-4957-97e1-0fbe461ecf9c.png">

5. Open one of the trees by clicking on the name

<img width="1350" alt="image" src="https://user-images.githubusercontent.com/57356919/211575292-c97f8ef5-e474-4447-a569-5b04be655b6f.png">

6a. Look at the unrooted tree by selecting Unrooted in Control panel > Mode

<img width="423" alt="image" src="https://user-images.githubusercontent.com/57356919/211578102-b7df3588-f0a9-4aa0-9631-d4f365ca869b.png">

6b. Go back to Rectangular Mode and root your tree (the outgroup is _Allochromatium vinosum_) by clicking on the branch > Tree structure > Re-root

<img width="433" alt="image" src="https://user-images.githubusercontent.com/57356919/211577275-119a6540-61c8-44df-9931-2cd0919c0bc6.png">

7. Display the bootstrap values in the Control Panel > Advanced > Bootstraps/ metadata > Display 

<img width="440" alt="image" src="https://user-images.githubusercontent.com/57356919/211578981-79dfe6f5-92af-45cb-adb4-38701468cb70.png">

8. Compare the Bootstrap values, topology and branch lengths of the three trees. 
   - What is striking? 
   - Which gene tree has more resolution?
   - Which gene tree has better support?
   - Does this correlate to what we observed in the alignments? 

9. Let's play around a bit iTol and make pretty trees :). You can find some help [here](https://itol.embl.de/help.cgi#annot)  
<br/><br/>

# 16S AMPLICON ANALYSIS
**Copy the raw sequencing material to your home directory.**

```
cp -r /bioinf/courses/marmic-bioinf-intro/week1/MarMic_16S_reads ~/
```

### dada2 installation    
Before you can start digging into the analysis, you have to set up your environment to be able to use some libraries in R.
<br/>
DADA2 is a software/R library that is widely used for community analyses based on amplicon sequencing data. It takes you from raw data, through read cleaning, to taxonomic assignment. You can read more about it here: https://bioconductor.org/packages/devel/bioc/vignettes/dada2/inst/doc/dada2-intro.html
<br/><br/>
Activate your dada2 environment in your Mate Terminal in ThinLinc and start RStudio from the terminal.
<br/><br/>
Once you have R up and running, you will load up the dada2 library and ask R what library version is installed (for your documentation!):

```
library(dada2); packageVersion("dada2")
```
### read filtering    

Your samples have been sequenced several times. This is the dataset of the first sequencing. This is why you find the string "round1" below. The following code will tell R where to find the input of raw sequences.

```
pathF_round1  <- "~/MarMic_16S_reads/fastq/pathF" # CHANGE ME to the directory containing the R1 fastq files before unzipping.
pathR_round1 <- "~/MarMic_16S_reads/fastq/pathR" # CHANGE ME to the directory containing the R2 fastq files before unzipping.
```
After we run the sequence filtering command in dada2, the cleaned reads will be put in a new directory called "calcul":
``` 
filtpathF_round1 <- file.path(pathF_round1, "calcul") # Filtered forward files go into the pathF/calcul/ subdirectory
filtpathR_round1 <- file.path(pathR_round1, "calcul") # ...
``` 
The following code checks whether each read has a partner (remember paired-end sequencing!):
``` 
fastqFs_round1 <- sort(list.files(pathF_round1, pattern="fastq.gz"))
fastqRs_round1 <- sort(list.files(pathR_round1, pattern="fastq.gz"))
if(length(fastqFs_round1) != length(fastqRs_round1)) stop("Forward and reverse files do not match.")
``` 
Now we can finally filter the reads according to arbitrary thresholds:
``` 
filterAndTrim(fwd=file.path(pathF_round1, fastqFs_round1), filt=file.path(filtpathF_round1, fastqFs_round1),
              rev=file.path(pathR_round1, fastqRs_round1), filt.rev=file.path(filtpathR_round1, fastqRs_round1), maxEE=c(2,5), maxN=0, minLen = 100,
              compress=TRUE, verbose=TRUE, multithread=TRUE)
```
Let's have a look at some sequences before and after filtering.    
Since all raw files already have their sample name in their filename, we can parse it out and call up samples individually:
```
SnameF <- sort(list.files(pathF_round1, pattern="_R1_001.fastq", full.names = TRUE))
SnameR <- sort(list.files(pathR_round1, pattern="_R2_001.fastq", full.names = TRUE))
# Extract sample names, assuming filenames have format: SAMPLENAME_XXX.fastq
sample.names <- sapply(strsplit(basename(SnameF), "_"), `[`, 1)
```
Now we can plot the quality of (for example) the first five samples before filtering:
```
# for R1/forward:
plotQualityProfile(SnameF[1:5])

# for R2/reverse:
plotQualityProfile(SnameR[1:5])
```
And after filtering:
```
SnameF_filt <- sort(list.files(filtpathF_round1, pattern="_R1_001.fastq", full.names = TRUE))
SnameR_filt <- sort(list.files(filtpathR_round1, pattern="_R2_001.fastq", full.names = TRUE))
sample.names.filt <- sapply(strsplit(basename(SnameF_filt), "_"), `[`, 1)
plotQualityProfile(SnameF_filt[1:5])
plotQualityProfile(SnameR_filt[1:5])
```
Are you satisfied with the filtering or would you change any parameter(s)?    
Use the `?` to see what filterAndTrim does, and what the various options are here.    
<br/>
*before cleaning:*    
![raw](https://user-images.githubusercontent.com/38704725/213704686-692f4ab1-3cfb-4d0f-a7a9-b8ceb9cb6497.jpg)
*after cleaning:*    
![cleaned](https://user-images.githubusercontent.com/38704725/213704739-be434358-74b6-4971-847b-e8c74b9d4311.jpg)

<br/>
<br/>

### learning the error rate     

Now we need to learn the error rates of our data. From the dada2 documentation: "The DADA2 algorithm makes use of a parametric error model (err) and every amplicon dataset has a different set of error rates. The `learnErrors` method learns this error model from the data by alternating estimation of the error rates and inference of sample composition until they converge on a jointly consistent solution. As in many machine-learning problems, the algorithm must begin with an initial guess, for which the maximum possible error rates in this data are used (the error rates if only the most abundant sequence is correct and all the rest are errors)." This step takes a while without producing on-screen output, so don't worry if nothing happens for a good few minutes.

```
filtpathF_round1_filt <- "~/MarMic_16S_reads/fastq/pathF/calcul" # set the working directories
filtpathR_round1_filt <- "~/MarMic_16S_reads/fastq/pathR/calcul"
filtFs_round1_filt <- list.files(filtpathF_round1_filt, pattern="fastq.gz", full.names = TRUE) # check if all files are there
filtRs_round1_filt <- list.files(filtpathR_round1_filt, pattern="fastq.gz", full.names = TRUE)
sample.names_round1_filt <- sapply(strsplit(basename(filtFs_round1_filt), "_"), `[`, 1) # Assumes filename = samplename_XXX.fastq.gz
sample.namesR_round1_filt <- sapply(strsplit(basename(filtRs_round1_filt), "_"), `[`, 1) # Assumes filename = samplename_XXX.fastq.gz
if(!identical(sample.names_round1_filt, sample.namesR_round1_filt)) stop("Forward and reverse files do not match.") # make sure each sample is paired
names(filtFs_round1_filt) <- sample.names_round1_filt
names(filtRs_round1_filt) <- sample.names_round1_filt

# Set a seed so that the simulation is reproducible!!
set.seed(1111113)
# Learn forward error rates
errF_round1_filt <- learnErrors(filtFs_round1_filt, nread=1e6, multithread=TRUE)
# Learn reverse error rates
errR_round1_filt <- learnErrors(filtRs_round1_filt, nread=1e6, multithread=TRUE)
# Sample inference and merger of paired-end reads

# Plot the visual output and save it into your working directory:
png(filename="~/MarMic_16S_reads/errF_round1_filt.png")
plotErrors(errF_round1_filt, nominalQ=TRUE)
dev.off()

png(filename="~/MarMic_16S_reads/errR_round1_filt.png")
plotErrors(errR_round1_filt, nominalQ=TRUE)
dev.off()
```
### dada2 magic
   
Now we will dereplicate the reads and merge R1 and R2.    
- dereplicating means that we remove sequences that are 100% identical. This will reduce the computational demand for downstream analyses.    
- merging will combine forward and reverse reads and find sequence variants.

```
mergers_round1_filt <- vector("list", length(sample.names_round1_filt))
names(mergers_round1_filt) <- sample.names_round1_filt
for(sam in sample.names_round1_filt) {
  cat("Processing:", sam, "\n")
  derepF_round1_filt <- derepFastq(filtFs_round1_filt[[sam]])
  ddF_round1_filt <- dada(derepF_round1_filt, err=errF_round1_filt, multithread=TRUE)
  derepR_round1_filt <- derepFastq(filtRs_round1_filt[[sam]])
  ddR_round1_filt <- dada(derepR_round1_filt, err=errR_round1_filt, multithread=TRUE)
  merger_round1_filt <- mergePairs(ddF_round1_filt, derepF_round1_filt, ddR_round1_filt, derepR_round1_filt)
  mergers_round1_filt[[sam]] <- merger_round1_filt
}
rm(derepF_round1_filt); rm(derepR_round1_filt)
```
This last step was the actual magic of dada2.    
SPLITTING SEQUENCES INTO ASVs (Amplicon Sequence Variants)    
<br/><br/>
Now we will write a sequence table with the output of the dada2 magic. Having a table can be handy for running statistical tests or feeding this table as input into another analysis software. We are also saving it as a text file and as an R data file.
```
seqtab_round1_filt <- makeSequenceTable(mergers_round1_filt)
write.table(seqtab_round1_filt, file="~/MarMic_16S_reads/seqtab_SNF.txt")
# Just as a backup, we are also saving the R working dataset:
saveRDS(seqtab_round1_filt, "~/MarMic_16S_reads/seqtab_SNF.rds") # CHANGE ME to where you want the sequence table saved
```
### removing chimeras
```
seqtab.nochim.SNF <- removeBimeraDenovo(seqtab_round1_filt, method="consensus", multithread=TRUE)
```
**Do you know what PCR chimeras are and why we need to remove them?**

### assigning taxonomy
Now this is one of the most crucial steps!!    
We will use a reference to assign taxonomy to our cleaned, non-chimeric sequences. I downloaded two different reference databases for you from the SILVA database. You can choose one randomly - but make sure that not all your classmates pick the same!!

```
taxa_SNF <- assignTaxonomy(seqtab.nochim.SNF, "/bioinf/courses/marmic-bioinf-intro/week1/MarMic_16S_reads/refs/silva_nr_v132_train_set.fa", multithread=TRUE)
```
OR
```
taxa_SNF <- assignTaxonomy(seqtab.nochim.SNF, "/bioinf/courses/marmic-bioinf-intro/week1/MarMic_16S_reads/refs/silva_nr_v132_train_set_lgew.fa", multithread=TRUE)
```

Save it again.

```
saveRDS(seqtab.nochim.SNF, "~/MarMic_16S_reads/seqtab_nochim_SNF.rds")
saveRDS(taxa_SNF, "~/MarMic_16S_reads/taxa_SNF.rds")
```
We can now make a table to show how many reads were filtered out at each step:

```
# assign the filtered reads to a variable out1:
out1 <- filterAndTrim(fwd=file.path(pathF_round1, fastqFs_round1), filt=file.path(filtpathF_round1, fastqFs_round1),
              rev=file.path(pathR_round1, fastqRs_round1), filt.rev=file.path(filtpathR_round1, fastqRs_round1), maxEE=c(2,5), maxN=0, minLen = 100,
              compress=TRUE, verbose=TRUE, multithread=TRUE)

# pull out the read numbers from each output file along the way:
track1 <- cbind(out1[,1], out1[,2], rowSums(seqtab_round1_filt), rowSums(seqtab.nochim.SNF))
colnames(track1) <- c("input","filtered","tabled", "nonchim")
rownames(track1) <- sample.names_round1_filt
head(track1)

# How does the summary table look like?
head(track1)

write.table(track1, file="~/MarMic_16S_reads/read_stats.txt")
```

### a bit of data visualization
We need some more libraries in R for visualizations and plotting.
```
library(phyloseq); packageVersion("phyloseq")
library(ggplot2); packageVersion("ggplot2")
```
You can find more information about these two packages here:    
https://ggplot2.tidyverse.org/    
https://joey711.github.io/phyloseq/    
<br/>
Let's assume you took a break or closed R in the meantime.     
You can always read in your data again from your backups that you saved with `saveRDS()`.    
Don't worry if you have not managed to perform all the steps until here. You can also use my data from here on. You find it here: /bioinf/courses/marmic-bioinf-intro/week1/MarMic_16S_reads/original/
<br/>
Now open up R again and read in the data:
```
library(phyloseq); packageVersion("phyloseq")
library(ggplot2); packageVersion("ggplot2")
taxa_allclean <- readRDS("/bioinf/courses/marmic-bioinf-intro/week1/MarMic_16S_reads/original/taxa_SNF_lgew.rds")
seqtab.nochim_allclean <- readRDS("/bioinf/courses/marmic-bioinf-intro/week1/MarMic_16S_reads/original/seqtab_nochim_SNF_lgew.rds")
```
Additionally, we will read in some METADATA 💯     
Open a second Terminal Window and have a look at your metadata with `head` `less` or `cat`. 
```
less /bioinf/courses/marmic-bioinf-intro/week1/MarMic_16S_reads/MarMic_map.txt
```
Read in that metadata table too:
```
samdf_allclean <- read.delim("~/Desktop/MarMic_16S_reads/MarMic_map.txt", header=T)
samdf_allclean <- as.data.frame(samdf_allclean)
row.names(samdf_allclean) <- samdf_allclean$Subject
```
We now construct a phyloseq object directly from the dada2 outputs.
```
ps <- phyloseq(otu_table(seqtab.nochim_allclean, taxa_are_rows=FALSE), 
               sample_data(samdf_allclean), 
               tax_table(taxa_allclean))
```
It is more convenient to use short names for our ASVs (e.g., ASV21) rather than the full DNA sequence when working with some of the tables and visualizations from phyloseq, but we want to keep the full DNA sequences for other purposes like merging with other datasets or indexing into reference databases like [the Earth Microbiome Project](http://www.earthmicrobiome.org/). For that reason, we will store the DNA sequences of our ASVs in the refseq slot of the phyloseq object and then rename our taxa to a short string. That way, the short new taxa names will appear in tables and plots, and we can still recover the DNA sequences corresponding to each ASV as needed with `refseq(ps)`.
```
dna <- Biostrings::DNAStringSet(taxa_names(ps))
names(dna) <- taxa_names(ps)
ps <- merge_phyloseq(ps, dna)
taxa_names(ps) <- paste0("ASV", seq(ntaxa(ps)))
ps
```
![phyloseq](https://user-images.githubusercontent.com/38704725/213863407-7b62f9ea-0ebf-48df-9c8c-91ab66c479ee.jpg)
Let's start plotting!!    
For example, we can plot some simple alpha diversities and compare different treatment groups.
```
plot_richness(ps, x="Type", measures=c("Shannon", "Simpson"), color="OmyR0M9MM")
plot_richness(ps, x="fl", measures=c("Shannon", "Simpson"), color="OmyR0M9MM")
```
Do you see any patterns in this data?    
What could "Type" and "fl" mean?
<br/><br/>
Next, we can look at beta diversities. We are creating an NMDS plot. As distances, we take Bray Curtis distances.
```
# Transform data to proportions as appropriate for Bray-Curtis distances
ps.prop <- transform_sample_counts(ps, function(otu) otu/sum(otu))
ord.nmds.bray <- ordinate(ps.prop, method="NMDS", distance="bray")

plot_ordination(ps.prop, ord.nmds.bray, color="Type", title="Bray NMDS")
```
Check with `?` what other distances we could calculate `?plot_ordination`.    
Hint: you will have to click through a few help windows.
<br/><br/>
Lastly, I would like you to show the bacterial composition in barplots.
```
# Barplot
top20 <- names(sort(taxa_sums(ps), decreasing=TRUE))[1:20]
ps.top20 <- transform_sample_counts(ps, function(OTU) OTU/sum(OTU))
ps.top20 <- prune_taxa(top20, ps.top20)
plot_bar(ps.top20, x="Type", fill="Family") + facet_wrap(~OmyR0M9MM, scales="free_x")
```
- Why do you think we subsampled the dataset here?
- At what taxonomic level are we plotting the composition?
- How would it be possible to choose a different taxonomic level?
- Do you see differences in the plots depending on what SILVA reference we used for assigning taxonomy?
- Do you see a difference in the microbial composition of host poop depending on host migratory genotype?
<br/><br/><br/><br/>
**Bettmümpfeli**    
I am tired of the default R colors. I also think it does not look so great if somebody uses the default R colors for plots in their final theses. If you want to find great color combinations, you can check out [Color Lisa](http://colorlisa.com/). You will then adjust your code accordingly. For example choosing your own colors:
```
p <- plot_ordination(ps.prop, ord.nmds.bray, color="OmyR0M9MM", title="Bray NMDS with prettier colors", )
allGroupsColors<- c("tan1","deepskyblue", "tan3")

p + scale_color_manual(values = allGroupsColors) + geom_point(size = 2)
```

Or choosing colors chosen by famous Salvador Dalí from COlor Lisa:
```
DaliColors <- c("#40798C","#BCA455","#805730")
p + scale_color_manual(values = DaliColors) + geom_point(size = 4)
```
![dali](https://user-images.githubusercontent.com/38704725/213870369-fd93b293-3e2e-435a-ab60-1577836291d3.jpg)

