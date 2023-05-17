# FastQc

 What is the structure of a FASTQ file?
- How is the quality of the data stored in the FASTQ files? How are paired reads
 identified?
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?
 


# Reads Processsing

- How many reads have been discarded after trimming?
 About 30986, it recieved 34624 reads and out putted 3271
 
- How can this affect your future analyses and results?
  It depends on several factors. If the discarded reads were biased in any way, that can have a large effect on the results of a differential 
  expression analysis, skewing the ratio of reads. Assuming that Trimmomatic is not biased, if we are too strict in removing reads, it is possible that 
  we will throw away too many of the reads from less expressed genes, effectively eliminating them from the analysis.

- How is the quality of your data after trimming?
  After Trimming the RNA data with Trimmomatic, the adapters disappeared and the Phred scores were high enough

- What do the LEADING, TRAILING and SLIDINGWINDOW options do?
 
  These three options allow us to fine tune the allowed quality of bases in different parts of the read. SLIDING WINDOW takes the average quality of 
  over a user-defined number of bases and compares to a user-defined score. It slides over the read and cuts where the quality is below the set score. 
  The LEADING and TRAILING options do the same but only at the start and end of the read, respectively. However, they check the score of each base 
  separately and cut each base that does not reach the user-defined threshold score until they reach one that does.

# Assembly

-What information can you get from the plots and reports given by the assembler (if
  you get any)?

  When Canu is run, the following information is obtained; k-mer occurrence, initial number of reads, number of trimmed reads, number of corrected reads 
  and others.Quality measures, such as the coverage and the N50 value can be gotten.

-What intermediate steps generate informative output about the assembly?

  The intermediate steps of quality checking and trimming generate useful information. For example, the read length histogram and overlap information 
  can 
  inform us of the general quality of the data that is being used.

- How many contigs do you expect? How many do you obtain?

  We should expect atleast one contig, but I got three contigs
 
- What is the difference between a ‘contig’ and a ‘unitig’?

  A unitig is a group of true overlapping fragments from overlapping sections of the genome (non-repetitive) that together make a common sequence and 
  donot overlap fragments that conflict the common sequence.
  A contig is a contiguous sequence of ordered unitigs and do not have gaps.

-What is the difference between a ‘contig’ and a ‘scaffold’?
  A contig is a contiguous sequence of ordered unitigs and do not have gaps
  A scaffold is a collection of contigs, of which their order and orientation is known but there are gaps of known length but unknown sequence between 
  the contigs. Contigs can be assembled into scaffolds if there are paired reads with one of the reads in one contig and the other one in a different 
  one.

- What are the k-mers? What k-mer(s) should you use? What are the problems and
  benefits of choosing a small kmer? And a big k-mer?
  
  k-mers are subsequences of length k contained within a biological sequence and it is used to construct de Bruijn graph. Smaller k-mer length causes 
  more overlap graphs and can identify even reads with small overlap, but which makes complicated de Bruijn graph to solve which is computationally 
  expensive, a larger k-mer graph would decrease complexity of the de Bruijn graph and also can help cover the entire repeat region but would miss out 
  region with small overlaps.

# Assembly Evaluation

- What do measures like N50, N90, etc. mean? How can they help you evaluate the
  quality of your assembly? Which measure is the best to summarize the quality of
  the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
  
  N50 is defined as the smalle contig S in the sorted list of all the contigs, where the cumulative length of largest contig to contig S at least 50 % 
  of the total length of the genome. This in N90 becomes 90% of the genome size. This is used to assess the quality of the assembly and larger the N50 
  and N90 are the number of contig decreases, which increases assembly quality. There is no one shot answer for this, we need to consider the length of 
  N50 to understand the quality of the assembly, the largest contig size to see the coverage on the reference genome, the total size of the genome and 
  its completeness to compare with reference. It is best to analyse with all the features and plus with a reference genome if available.

- How does your assembly compare with the reference assembly? What can have
  caused the differences?

  The output assembly is little shorter than the reference, it can be due to stochastic seed in canu assembler. But the genome aligns completely with 
  the reference, indicating that they are almost same

- Why do you think your assembly is better/worse than the public one?

  There doesn't seem to be a big difference between assemblies, as the dot plots were fine. Prokaryotic genomes are small and easy to assemble as they 
  do not have repeats that are very long, and thus the assemblies are equal in spite of using different software. If I had to highlight a difference, it 
  would be that the duplication/overlap in my assembly was eliminated by Circlator so maybe the quality is slightly higher in my assembly. However, the 
  public assembly assembled the phage sequence which might also be interesting

- When running metaQuast for a metagenome, it may happen that very few contigs
  map back to the reference genomes.
- Is this expected? 

  Yes, it is expected that when running metaQuast for a metagenome, only a small fraction of contigs may map back to reference genomes. This is because 
  metagenomic samples often contain a complex mixture of DNA from multiple organisms, including both known and unknown species
  The reference genomes used in metaQuast are typically a limited set of well-characterized genomes that may not cover the full diversity present in the 
  metagenomic sample. Additionally, the sample may contain novel or highly divergent organisms for which reference genomes do not exi
- Does that mean your assembly is bad? Why?
  No

 # Annotation

- What types of features are detected by the software? Which ones are more reliable
  a priori?

  The tool used for feature detection is prokka. It can identify features like CDS, rRNA, tRNA, signal peptide, genes, repeat region and misc RNA. Since 
  the organism is prokaryote, we can rely on all the features by it.

- How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
  The following features were detected organism: Genus species strain

  My sample :No. of RNA genes (rRNA/tRNA/tmRNA) 6/51/1, contigs: 2, bases: 2619189, CDS: 2621
  Author : No. of RNA genes (rRNA/tRNA/tmRNA) 6/48/1, contigs : ,bases: 2,331,855 , CDS: 1876

- Why is it more difficult to do the functional annotation in eukaryotic genomes?

- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
  would you tackle that problem?
  1343  genes, so I decided to do annotation refinement and got 869 genes. I also used another tool EggNog Mapper to annotate and got just 1 
  hypothetical protein

- How can you evaluate the quality of the obtained functional annotation?
  One option would be to combine annotations from different software and see whether there is consensus between them or not

- How comparable are the results obtained from two different structural annotation
  softwares?
  Results were consistent to some extent, but EggNog Mapper didnt annotate hypothetical proteins.The main differences were in the output format. The 
  information from eggNOG-mapper  had extra information like the  KEEG ID which completes the annotation from Prokka
# Synteny

-How relevant is the output format that you choose?

  It is relevant because the visualisation software require a specific format for the input file. For example, while ACT requires tab separated values

-How do the resulting hits vary when you change the minimum e-value?
  The e-value determines how random the sequence was aligned with the target sequence and lower values are better. When minimum e-value is raised, it 
  can cause to hit random region of the target sequence. To obtain more accurte result, the lower e-value has to be considered. For a smaller query 
  sequence, the e-value might be higher due to random hits
- How is the alignment score calculated?
  The alignment score is calculated as the sum of substitution and gap scores. Substitution scores are given by a table, such as the BLOSUM or PAM 
  tables, and give points depending on how "close" the given amino acid or nucleotide is to it's counterpart in the other sequence. The gap score is the 
  sum of a gap opening penalty (G) and the gap extension penalty (L), typically set to high G and low L. The best alignment is the one with the lowest 
  score, though this does not necessarily mean that the highest scoring sequence is truly the most related.

- How important is the number of threads when you blast against a database, or
  against a particular sequence?
 
  A higher number of threads allows BLAST to work more quickly, processing available data at a faster rate. This is effective for both searching a 
  database and a particular sequence, as long as the database is available locally. However, if blasting against only a single sequence, a single 
  thread should be enough, unless the sequence is extremely large



# BWA

 -What percentage of your reads map back to your contigs? Why do you think that is?
  
  ERR2036629 : 99.5% , ERR2036630: 99.56%  ERR2036631: 69.62%,  "ERR2036632: 71.96%,  ERR2036633 : 99.73%
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and 
  eukaryotic projects?
  
  In eukaryotic organisms, there are intrones which causes gaps in the contigs while mapping the RNA reads back to it. There is another concern due to 
  multiple splicing of proteins, which makes it harder also to map the RNA and get the proper count. This is not expected in case of prokaryotic 
  organism

- What percentage of reads map to genes?
  ERR2036629 : 3.3% , ERR2036630: 2.7%  ERR2036631: 1.9%,  "ERR2036632: 20.05%,  ERR2036633 : 2.7%

- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
  57313450 for bioleaching samples and 128723538 for contineous samples

- What do you interpret from your read coverage differences across the genome?
  It can be seen that most of the genes are expressed, but some are over and under expressed according to the condition. And some genes are exclusively 
  expressed only in the particular condition

- Do you see big differences between replicates?
  There is some variance between the biological replicates but they are around the same order of magnitude. The technical replicates, on the other hand, 
  are exactly the same in every way except for one sample that is completely different.

# HTSEQ
- What is the distribution of the counts per gene? Are most genes expressed? How
  many counts would indicate that a gene is expressed?
 
  The expression count varies from 0 to ~250000 per gene and almost all the genes are expressed. The count information to say whether the gene is 
  expressed depends on the treshold we keep, if gene with lower count is considered for analysis, most of the genes can be said to be expressed. If 
  genes which are highly expressed is the requirement, small count with a treshold can be said to be not expressed.


- In the metagenomics project, the data doesn’t offer enough statistical power for a
  differential expression analysis. Why not? What can you still tell from the data only
  from the read counts?
  This due to the following reasons ;
  Sample Size: Metagenomics datasets often have a limited number of samples or biological replicates and small samples affects statistical power
  
  Variability and Complexity: Metagenomic datasets typically contain complex microbial communities with diverse species and strains

  Heterogeneity: Metagenomic datasets often exhibit high heterogeneity in microbial composition and abundance across samples
 Despite low statistical power, we can still tell on the taxonomic profilling,functional profilling, diversity and comparative anaöysis
  
# DESEQ

- If your expression results differ from those in the published article, why could it be?
 
  The expression data seems promising from the analysis, where most of the genes from the paper could be found. But if the data differs, it could 
  be due to parameters set to remove low quality reads, the reference genome which was produced which might be missing the genes to get the RNA data to 
  get mapped.

- How do the different samples and replicates cluster together?

  The replicates seem to be clusterd together with only 9% of the data variance. And the samples from different condition vary by 84%.

- What effect and implications has the p-value selection in the expression results?
  The selection of p-value depends upon the stringency on the output. If two cultures with very small changes in the experimental condition should be 
  treated with a higher p-value to find any difference. Else if major difference have to be analysed or showcased, lower p-value can be used.

- What is the q-value and how does it differ from the p-value? Which one should you
  use to determine if the result is statistically significant?

  The q-value is a p-value that has been adjusted to take into account False Discovery Rate, which becomes an issue with multiple testing. As each 
  condition and each gene is tested multiple times, using the q-value is the safer bet.

- Do you need a normalization step? What would you normalize against? Does
  DESeq do it?
 
  Normalisation is needed in order to be able to compare between samples. DESeq requires an input of raw counts and performs the normalisation itself. 
  It corrects for library size, which means that it will normalise it so the total number of reads is the same for all the samples, which will make the 
  counts for each gene comparable between samples.

- What would you do to increase the statistical power of your expression analysis?
 
  Technical replicates can improve statistical power to an extend and can get void of technical errors. But to increase the power drastically, 
  biological replicates are needed

- In the metagenomics project, the data doesn’t offer enough statistical power for a
  differential expression analysis. Why not? What can you still tell from the data?
  taxonomic profilling,functional profilling, diversity and comparative anaöysis

# post Mapping questions

- What is the structure of a SAM file, and how does it relate to a BAM file?

  A SAM file has, for each read in it, a header with the name of the read, the name of the reference and the position of the read on the reference 
  sequence. It also includes some other information in the header about the quality of the mapping and where the next read maps. Finally, it includes 
  the sequence of the read and a quality score for each base. A BAM file is simply a compressed, binary version of a SAM file. It includes all the same 
  information but is considerably smaller and can't be read by a normal text editor.
- What is the structure of vcf and bcf files?
 
  A vcf or variant call format stores gene sequence variation. It consists in a header where lines start with # or ##, and the variant information in 8 
  mandatory tab separated columns. A bcf file is the binary equivalent
