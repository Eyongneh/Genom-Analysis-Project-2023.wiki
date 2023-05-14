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

Two out of the three contigs aligned to the reference genome; however, and one was labeled as missassembled, probably because the alignment to the reference genome was not perfect. The remaining one contigs did not align to the reference, probably because they are shorter, less reliable sequences than the longest contig, so it is unlikely that these contigs contained relevant information and they can be excluded from later analyses.











