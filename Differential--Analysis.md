# RNA Mapping

Using the trimmed reads from trimmomatics, we then map the reads to our genome and count the number of alignment on each gene. We can use Burrows Wheeler Alignment for this purpose(BWA tool). The algorithm we can use is BWA-MEM, which is for sequences between 70bp to 1 Mbp in length.

The output of BWA produces alignement in BAM files, which can be sorted using samtools and corverted to SAM files. This sorted SAM alignment is then used in HTSeq to get the count information of each gene. HTSeq uses a GFF file format, which is one of the output file from prokka ( but I first removed all the fasta sequences in the GFF file). To produce alignment using BWA, we have to index our genome. The genome used here is output fna given by prokka.

for SAMPLE in ERR2036629 ERR2036630 ERR2036631 ERR2036632 ERR2036633
do
    #Index the genome assembly
    bwa index $REFERENCE
    #Map the reads
    bwa mem $REFERENCE $INPUT_FILE/${SAMPLE}_1P.fq.gz $INPUT_FILE/${SAMPLE}_2P.fq.gz | samtools sort -o ${SAMPLE}.bam -
    #Index the sorted alignments to improve search speed
    samtools index ${SAMPLE}.bam
    #Count features
    htseq-count --format=bam --stranded=reverse --type=CDS --order=pos --idattr=ID ${SAMPLE}.bam $ANNOTATION_FILE/03_prokkamodified_L_ferri.gff > ${SAMPLE}_htseq_counts.txt
done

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


# DESEQ Analysis

In this section, differential expression analysis is conducted to find the difference in gene expression between the two conditions (continuous culture with iron and bioleaching cultures containing chalcopyrite(CuFeS2)) in which the organism have grown. For this analysis, output of htseq is used in a R package called DESeq2. The input for DESeq2 is created as from the [manual](https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf). The two input files for the DESeq2 are [table with conditon](https://github.com/akshaips/GenomeAnalysis/blob/master/images/deseq/condition_table.csv) and [count table](https://github.com/akshaips/GenomeAnalysis/blob/master/images/deseq/count_table.csv). The R script used for DESeq2 is [here](https://github.com/akshaips/GenomeAnalysis/blob/master/scripts/deseq2.r).

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/f9941d2c-04ad-4fa7-9e5e-82720dc8b6c2)



![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/102d6082-d602-486c-ad40-b0fafab89734)





