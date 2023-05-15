# **1.1 Genome Assembly**
 Inorder to be able to understand the mechanisms behind the metabolic capabilities of L. ferriphilum, we need to analyse its whole genome. The analysis will be done with the same data that Christel et al used in the paper and  we will try to replicate their results. Thus we will be starting with the assembly of the sequenced reads and annotating the genome both structurally and functionally. The results can then be interpreted by looking at the known capabilities of L. ferriphilum and attempt to explain them with the results as well as possibly finding unknown capabilities.

The first step of the analysis was to assemble the reads from the PacBio sequencing data provided by the authors of the L. ferriphilum paper. The tool chosen to perform this analysis was Canu, one of the relatively few assembly programs that support assembling sequences from only PacBio data. Canu not only assembles the reads into contigs but also performs a quality assessment and trims the reads of any low quality regions before assembling. For this reason, no thorough quality assessment was run separately on the reads before Canu was run

The following command was used to run Canu:

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/7ff3a2c1-2498-44f6-bda3-da92149056d0)

-d to set the directory name for the output files
genomeSize is obtained from the paper and given as 2.41 million bases
useGrid=False useGrid to false in Canu means that distributed computing will not be used, and all computations will run locally on a single computer or node.

The quality checks that Canu ran on the data showed that most of the sequenced reads, around 95% of them, are of too low quality and had to be thrown out. However, this was only ~2% of the bases that the entire set of reads covered, so this was likely not an issue. Most of the remaining reads then had to be trimmed to some extent but this was also to be expected given the likely presence of primers and possibly contaminants in the data. This did show, however, that quality control steps are vital before going ahead with the assembly.

The result of the assembly was a total of 3 contigs, with the largest one being 2567294 bases long. This and the other two contigs was a bit longer than the sequence used by Christel et al in the article, their sequence was 2569357 bases long. This was then evaluated in the next step of the analysis.


## 1.2 Asssembly Evaluation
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

## Questions
-What information can you get from the plots and reports given by the assembler (if
  you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?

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

Pokka was ran and it identified 2679 genes of which 2621 are CDS The result is almost similar to the results from the article, where they have 2541 genes with 2,486 coding sequence. The difference in numbers  might be due to difference in paramters used while runnng prokka to identify these genes.

# EggNogMapper




# Questions

- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?












