
# RNA Mapping

Using the trimmed reads from trimmomatics, we then map the reads to our genome and count the number of alignment on each gene. We can use Burrows Wheeler Alignment for this purpose(BWA tool). The algorithm we can use is BWA-MEM, which is for sequences between 70bp to 1 Mbp in length.

The output of BWA produces alignement in SAM files, which can be sorted using samtools and corverted to BAM files. This sorted BAM alignment is then used in HTSeq to get the count information of each gene. HTSeq uses a GFF file format, which is one of the output file from prokka ( but I first removed all the fasta sequences in the GFF file). To produce alignment using BWA, we have to index our genome. The genome used here is output fna given by prokka.

    **for SAMPLE in ERR2036629 ERR2036630 ERR2036631 ERR2036632 ERR2036633**
    **do**
    **#Index the genome assembly**

    **bwa index $REFERENCE**

    **#Map the reads**

    **bwa mem $REFERENCE $INPUT_FILE/${SAMPLE}_1P.fq.gz $INPUT_FILE/${SAMPLE}_2P.fq.gz | samtools sort -o ${SAMPLE}.bam -**

    **#Index the sorted alignments to improve search speed**

    **samtools index ${SAMPLE}.bam**

    **#Count features**

    **htseq-count --format=bam --stranded=reverse --type=CDS --order=pos --idattr=ID ${SAMPLE}.bam $ANNOTATION_FILE/03_prokkamodified_L_ferri.gff > 
    ${SAMPLE}_htseq_counts.txt**

    **done**

mem is the BWA algorithm used (BWA-MEM), which is designed for sequences ranging from 70bp-1Mbp. It is also the faster and more accurate out of the three different BWA algorithms.
-o is the output from the indexing in Bam file format
After that, BWA takes trimmed paired-end reads for the forward (P1) and reverse (P2) strand.
BWA outputs a BAM file containing the alignment, but this this is a large file, the result was immediately  converted to a Sam file using Samtools index 
and pipped to HTSeq for reads counting.

--format=bam : format of input data data, sam or bam files for binary data

--stranded=reverse : Means the data is from a stranded assay

--type=CDS : tells the program to use only CDS feature from gff
 
--order=pos : Data is sorted by alignment position

--idattr=ID : Gff  attribute to be used as feature ID


# Question And Answers Question And Answers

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



**BWA**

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

**HTSEQ**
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
  
**DESEQ**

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





# DESEQ Analysis

In this section, differential expression analysis is conducted to find the difference in gene expression between the two conditions (continuous culture with iron and bioleaching cultures containing chalcopyrite(CuFeS2)) in which the organism have grown. For this analysis, output of htseq is used in a R package called DESeq2. The input for DESeq2 is created as from the [manual](https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf). The two input files for the DESeq2 are two tables, one with the counts and the the other with the two conditions

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/f9941d2c-04ad-4fa7-9e5e-82720dc8b6c2)

**Table 1: Table with counts from each HTSEQ sample**

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/102d6082-d602-486c-ad40-b0fafab89734)

**Table 2 : Table with each sample amd its condition (metadData)**

The above datasets were inported into R using the following codes:

HTSEQ.combined <- read.csv("C:/Users/HP/Desktop/GENOME ANALYSIS/HTSEQ Files/HTSEQ combined.csv")

sampleFiles <- grep("ERR",list.files(directory),value=TRUE)
sampleNames <- c("ERR2036629",  "ERR2036630",  "ERR2036631",  "ERR2036632", "ERR2036633")
sampleCondition <- c("Continuous",  "Continuous",  "Bioleaching",  "Bioleaching", "Continuous")

sampleTable <- data.frame(sampleName = sampleNames,
                          fileName = sampleFiles,
                          condition = sampleCondition)

From the both input files, a DESeq dataset(dds) was created using the following code:

**dds <- DESeqDataSetFromMatrix(countData=HTSEQ.combined,**
 
                              **colData=metaData, **

                              **design=~condition, tidy=TRUE)**

 Summary results of differential expression was obtained by using the function **results(dds)**. The output shows the number and percentage of genes that are more expressed (up) or less expressed (down) in the Bioleaching culture samples as to the Continuous culture samples.

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/858c4389-737a-4c72-9748-c6a2445d7680)

It is seen that arount ~395(15.3%) genes are differentially expressed.

Different summary plots (PCA) was constructed from the dds dataset  or res results
![Rplot_PCA](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/a8107f28-f057-4eab-aaf9-333cb797abb0)

**PCA plot showing expression levels in the two conditions**

When we plot the samples,two differentiated clusters can be seen, one with Bioleaching samples  and the other with continuoes culture. 84% of the variance is explained by PC1, which tells about the difference between the two types of cultures conditions This supports differential expression of the organism in different conditions. The PC2 having 9% of the variation explains differences between the samples. This suggests that, majority of the difference is between the cultures conditions and there is a small fraction of difference between samples which may be due to experimental conditions, environmental conditions and others.

![Rplot valcano new](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/9ac2242b-2ac2-41f7-99ad-3a2082d43f3f)

More expressed genes in the bioleaching culture show higher levels of expression than those which are more expressed under continues conditions. Moreover, those genes with a higher expression for the bioleaching culture are more significant overall, as they appear closer to the upper right corner in the figure above

![Rplot_newMAplot](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/d714ce55-5d7b-4345-a246-515b2924b293)

**MA plot showing expression anaysis**


![heat_clean](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/7739ba2e-5f7c-4b51-92f8-4c766935fcdb)

HeatMap of selected genes of interest that are discusssed in the papaer believed to be responsible for the metabolic capabalities of species grown in the Bioleaching condition.
It can be seen that there is a distinct differences in the rate of expression of these gene in these two conditions. Most of the genes highly expressed in the Bioleaching condition are either lowly or not expressed expressed in the contineous condition

Also from filtering the data to plot heatmap for significant important genes, I tried to extract the genes and their functions to see if they are actually associated with the metabolic pathways discussed in the paper

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/c8299846-6ab1-4161-af3a-15e107a474d9)

# Discussion
In  the Heatmap image above , we can see a heat map which contains those genes with a log FC larger than 3 (in absolute values) and an adjusted p-value lower than 0.05, the cutoff for the p-value is more stringent mainly because with a looser p-value there were too many significant genes to interpret. Moreover, these are the genes that present the clearest differences between contineous and bioleaching cultures, so they should give an insight as to where the biggest differences lie.

In gene ID and function table,we can see diffrence in expressions of genes corresponding to polysaccharide synthesis, metal resistance, cytochrome genes, oxidative stress response and nitrogen fixation. Moreover, bioleaching cultures seem to have a higher expression in general, at least for most of the genes in the heatmap.
With the information from the article,from the heatmap, L. ferriphilum in bioleaching cultures would attach to the mineral, thus making use of the motility and chemotaxis genes; as well as metal resistance. The metal resistance genes present in the heatmap(medium expressed) are mostly copper efflux proteins, which is consistent as chalcopyrite (CuFeS2) as the bioleached mineral contains copper

L.ferriphilum in bioleaching cultures also form biofilms, which explains the increase in expression for some polysaccharide related genes. It is mentioned by Christel et al. that the expression of these biofilm genes might have been higher if the cells from the biofilms themselves were the ones sequenced instead of the cells in the bacteria medium.

Some cytochrome related genes have an increased expression in bioleaching cultures. This seems to be related to a change in stress condition, probably the same which caused an increase in expression for metal resistance genes. In the article it is mentioned that nitrogen fixation, oxidative stress response and pH homeostasis genes were not too affected by the change due to the controlled conditions of the experiment. If the bioleaching cultures had been exposed to more environmental stress, we might have seen higher changes in the expression of these genes, and maybe even more  higher changes in the cytochrome genes
Generally, the results from this analysis seems to agree with the findings from the article from Christel et al, but more detailed analysis like grouping the genes into general functions, doing a KEGG Mapper pathway would give a clearer insight on the metabolic functions of the specie of interest
Also maybe a  use of another software to assembly might improve this analysis to get more closely similar results to the paper.





