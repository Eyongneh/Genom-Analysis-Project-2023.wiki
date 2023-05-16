# **Genome Assembly**
 Inorder to be able to understand the mechanisms behind the metabolic capabilities of L. ferriphilum, we need to analyse its whole genome. The analysis will be done with the same data that Christel et al used in the paper and  we will try to replicate their results. Thus we will be starting with the assembly of the sequenced reads and annotating the genome both structurally and functionally. The results can then be interpreted by looking at the known capabilities of L. ferriphilum and attempt to explain them with the results as well as possibly finding unknown capabilities.

The first step of the analysis was to assemble the reads from the PacBio sequencing data provided by the authors of the L. ferriphilum paper. The tool chosen to perform this analysis was Canu, one of the relatively few assembly programs that support assembling sequences from only PacBio data. Canu not only assembles the reads into contigs but also performs a quality assessment and trims the reads of any low quality regions before assembling. For this reason, no thorough quality assessment was run separately on the reads before Canu was run

The following command was used to run Canu:

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/7ff3a2c1-2498-44f6-bda3-da92149056d0)

-d to set the directory name for the output files
genomeSize is obtained from the paper and given as 2.41 million bases
useGrid=False useGrid to false in Canu means that distributed computing will not be used, and all computations will run locally on a single computer or node.

The quality checks that Canu ran on the data showed that most of the sequenced reads, around 95% of them, are of too low quality and had to be thrown out. However, this was only ~2% of the bases that the entire set of reads covered, so this was likely not an issue. Most of the remaining reads then had to be trimmed to some extent but this was also to be expected given the likely presence of primers and possibly contaminants in the data. This did show, however, that quality control steps are vital before going ahead with the assembly.

The result of the assembly was a total of 3 contigs, with the largest one being 2567294 bases long. This and the other two contigs was a bit longer than the sequence used by Christel et al in the article, their sequence was 2569357 bases long. This was then evaluated in the next step of the analysis.

## Questions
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

## Asssembly Evaluation
After the assembly, assessing its quality is needed to see if it had to be reassembled or rechecked. For this, various software were used,I used QUAST and MUMmerplot as an extra check on the evaluation analysis were used for this purpose

QUAST (Quality Assessment Tool for Genome Assemblies) was used to generate a summary report of different metrics, plots of cumulative contig length, Nx and GC content, among others. An Icarus output is also generated, which displays the alignment of the contigs on the reference genome. The following code was used to run QUAST

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/b4fe8a05-8cf5-48bd-ae4c-fc6e0eb6f531)

-o indicates the output directory

-r is the reference genome

The following table is a summary report from QUAST's output

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/b83f8a80-4dcd-4a6b-9177-b60cd39ff588)

Two out of the three contigs aligned to the reference genome; and one was labeled as missassembled, probably because the alignment to the reference genome was not perfector or because it is shorter, less reliable sequences than the longest contig, so it is unlikely that the contig contained relevant information and can be excluded from later analyses. So I removed the last contigs and continued the analysis with the other two 

MUMmer is a tool that computes rapid alignments of entire genomes. With MUMmer, the Canu contigs file was aligned to the reference genome. Afterwards, a dot plot was computed by MUMmerplot. This was done sequentially in a bash script

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/280e22a9-0300-4cef-9033-79907f027f7b)

$INPUT and $REF are the contigs and reference sequence, respectively. -mum computes the matches between the two sequences, while -b and -c are for the sequence to compute both forward and reverse complement matches, and report them relative to the query sequence. -x, -y indicates the dimension of the  of the output plot, and --png its extension.

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/3774d96f-6a78-4ba7-abb0-3c868c38e51d)

Figure 1: GC content in the contigs (red) and the reference genome (black). The plot shows the amount of 100pb windows in the sequence that have certain %GC.

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/17bac826-3132-48a6-951b-4cace3594e39)

Figure2: MUMmer dot plot of the assembly (y) vs the reference genome (x). In red are represented the forward matches and in blue the reverse matches.

We can see the dot plot generated by MUMmerplot. A perfect alignment would be shown as a red diagonal line. The shown pattern indicates a relocation, which is in consensus with the information from QUAST. We can also see how the reverse complementary of the phage matches part of the genome, which was mentioned by Christel et al


# Questions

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

Structural annotation of the genome is needed in order to locate its genes and a functional annotation is used to find the product of the genes and their function. This will allow us to find which genes are responsible for L. ferriphilum's characteristic metabolism and where they are located in the genome. Prokka is a pipeline that can achieve whole genome annotation of bacterial, archaeal and viral genomes. Thus, the assembly was used as the input for Prokka, which was ran by the following code below

prokka --outdir $output --prefix 03_prokka_L_ferri $output/01_canu_dna_output.contigs.fasta --force

--outdir sets the name of the output directory; in this case, it is named 03_prokka_L_ferri.
--prefix indicates the prefix for the output files containing the annotation that will be saved in the output directory.
--force makes the code overwrite the output directory if it already exists.

The output from Prokka is a directory with various files that contain information on the annotated genes. The following table is a summary of the one found in the [Prokka manual](https://github.com/tseemann/prokka/blob/master/README.md#output-files)

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/7089a77a-672c-4714-9425-dd5825b0e084)

organism: Genus species strain
contigs: 2

bases: 2619189

CDS: 2621

CRISPR: 1

rRNA: 6

tRNA: 51

tmRNA: 1

Pokka was ran and it identified 2679 genes of which 2621 are CDS The result is almost similar to the results from the article, where they have 2541 genes with 2,486 coding sequence. The difference in numbers might be due to difference in paramters used while runnng prokka to identify these genes.

# Annotation Refinement
The prokka annotation was rerun again with same assembly, but this time the .faa data of ML-04 species was downloaded from NCBI and used as a second input,and another flag --protein addaed to the proka code. This helps proka to annotate the genome based on the proteins from ML-04 genes.
A great difference in the number of hypothetical proteins was noticed between the two annotations. In the annotation without the reference protein, I got 1343 while only 869 was seen with the annotation with the reference species. With this discripancies, I decided to use another tool to carry out the annotation. Another annotation was done with EggNog Mapper

# EggNogMapper

The results from prokka was validated using EggNOG-mapper. I used the [online server](http://eggnog-mapper.embl.de/) on the .ffa output data from  prokka annoation. 
The results of prokka and EggNOG-mapper matches in majority of cases, but there was a differnce in the CDS ~1854 for EggNogMapper and 2621 for Prokka with functional predictions. From the dataset given by the article, we see that it contains about 1,846 CDSs with functional predictions and this makes the EggNogMapper annotation more reliable. This means that most of the CDS identified by prokka from the assembly are hyppthetical proteins and other stuffs. But some diferences also existed between prokka and EggNogMapper, for example the first protein prediction from prokka was  a hypothetical protein while in EggNo-Mapper was Glyco_transf_4,Glycos_transf_1
Also eggNOG-mapper shows the taxa that was the best match and here it was Deinococcus-Thermus bacteria,and most of the preceeding ones came from Nitrospirae, the bacterial phylum to which Leptospirillum ferriphilum T belongs. For most proteins, Nitrospirae phylum was the best match, which suggests that the annotation is correct. But for some proteins, the best match was Bacteria. This might be due to the fact some proteins proteins are conserved among all bacterial species.Some proteins were not labelled neither as Nitropirae proteins nor as Bacteria proteins,horizontal gene transfer might be the cause of this. There may also be a lack of information about certain proteins in Nitrospirae. Regardless of the reason, this does not necessarily imply a wrong annotation, especially considering that most proteins are assigned to the correct phylum.

Given no contradictory information between annotations, and protein assignments are reasonable, eggNOG-mapper's output helps to validate the annotation.


# Questions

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

# Synterny Comparism

Comparison by synterny is one of a good way of visualising the conservation of homologous genes and conservation of their order between different species (BMC Bioinformatics). For this, we compared ML -04 species to the L. ferriphilum type strain.

To construct the synteny plots, a BLAST database was constructed from the L. ferriphilum type strain sequence. blastn was used to construct pairwise alignments of the ML-04 specie to this database. The following code was used to create the database and for the comparison with L. ferriphilum ML04. The following script was used to carryout the analysis and the ACT visualization was used to visualize the synterny

Leptospirillum ferriphilumT's genome in FASTA format was retrieved from the .gff file and one of the output files from Prokka annotation. It was compared to a second genome from a different Leptospirillum ferriphilum strain, ML-04,downloaded from NCBI. A comparison file was generated by aligning both sequences in BLAST. Lastly, both genomic sequences and comparison file was used as an input in the ACT programm.

**module load bioinfo-tools blast**
**input_contigs="/home/nehlang/Genom-Analysis-Project-2023/Code/canu_L_Ferri_combined.contigs.fasta"**
**output="/home/nehlang/Genom-Analysis-Project-2023/Analysis/synteny_output"**

**blastn -subject ML04FILE.fasta -query $input_contigs -outfmt 6 -out $output/synteny_out.tab**

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/bda7dc17-d355-425f-a0a6-03100377156b)

Figure 3: Synteny plots. ACT synteny plots can be seen here The L

The blastn search will output a BLAST archive file, indicated by the - outfmt 6 flag. ML-04 species was used to get a pairwise alignment with the -query input of the prokka .gff file

There are some glaring similarities as was expected. These is because these organisms are very closely related. There are three blocks of the genome in Leptospirillum ferriphilum T where the order is swapped compared to the ML-04 strain (hence the blue color), but within these blocks, genes follow the same order. In regions of lower homology marked in red,the genes seems to be oriented similarly in both strains, the percentage of identity is between 90-100%. Generally we can conclude that the order of genes is conserved, but genomic fragments are inverted. 

# Question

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











