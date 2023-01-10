# BLAST

Change directory to your working directory

```
cd /groups/misc/eei/marmic_2023
```

Look into the directory. There are 3 fasta files in there:

```
ls -l
```

> Mi3_METABAT_2-contigs.fasta
>
> P23star_CONCOCT_Bin_26-contigs.fasta
>
> Lottalein2_Lottalein2_nocov.2.fasta

There is also a .fa file in there.    
.fasta and .fa are both fasta files. Endings can be freely interchanged. You learned in the lecture this morning a little bit about common files formats in bioinformatics. .fa and .fasta can be AA or nucleotides. Here we work with nucleotide files (ATGC).

> random_sequence.fa
>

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

-in: the fasta file that will be used to build the reference database    
-out: a new name for the reference database    
-dbtype: what data you have (here we have nucleotides, it could also be AA)    
-title: name for the index files that will be created    
-parse_seqids: This flag indicates that the sequence IDs from the FASTA file should be included in the database so that they can be used in outputs as well as by other tools.    


Many new files were created:

```
ls -l
```

Now we will blast our mysterious random sequence against the newly created database:

```
blastn -query random_sequence.fa -db P23star_random_sequence_search -max_target_seqs 6 -max_hsps 1 -evalue 1e-6 -outfmt "7 qseqid sseqid length q1 en slen qstart qend sstart send evalue" -out P23star_random_sequence_blastn_top6.txt -num_threads 4
blastn -query random_sequence.fa -db Mi3_random_sequence_search -max_target_seqs 6 -max_hsps 1 -evalue 1e-6 -outfmt "7 qseqid sseqid length q1 en slen qstart qend sstart send evalue" -out Mi3_random_sequence_blastn_top6.txt -num_threads 4
```

-query: the sequence we are using to search    
-db: the reference database    
-max_target_seqs: how many hits we want to keep    
-max_hsps: only the best HSP per hit    
-evalue: 0.001 is very often used in the literature    
-outfmt: For the output we create a tab-separated output with comment lines creating columns for the query sequence ID, subject sequence ID, HSP alignment length, percentage identity of the alignment, subject sequence length, query sequence length, start and end positions in the query and subject, and the E value.    
-num_threads: we use four processors to speed up the computation    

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

And now I want them to blastn the query sequence against the newly installed NCBI reference from Markus!

# ALIGNMENT AND TREES

In your home (or your preferred directory), create a directory to start playing around with trees :)

```
cd ~
mkdir trees
cd trees
````
Copy the input directory with the selected sequences that we chose for you

```
cp -r /bioinf/courses/marmic-bioinf-intro/week1/trees/input .
ls -R
```
You should find a set of RecA genes and a set of SoxB genes. These were extracted from a set of MAGs of lucinid clam symbionts.
Now you are going to align these genes

```
mkdir output
mkdir output/align
mafft --maxiterate 1000 --localpair --thread 4 input/soxb_extraction.fna > output/align/soxb_mafft_aligned.fa
mafft --maxiterate 1000 --localpair --thread 4 input/reca_extraction.fna > output/align/reca_mafft_aligned.fa

```

Visualize your alignment in Aliview

```
aliview output/align/soxb_mafft_aligned.fa output/align/reca_mafft_aligned.fa
```
