
# Trimming

Reads were first preprocessed with Trimmomatic because, unlike Canu, the BWA aligner does not perform read preprocessing. The aim of this step was to remove adapters and low quality bases for subsequent analysis. The code was as it follows:

trimmomatic PE -phred64 -threads 4 $input_path/ERR2036629_1.fastq.gz $input_path/ERR2036629_2.fastq.gz\
ERR2036629_FP.fastq ERR2036629_FUP.fastq\
ERR2036629_RP.fastq ERR2036629_RUP.fastq\
LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36 \
ILLUMINACLIP:$TRIMMOMATICS_ROOT/TruSeq3-PE.fa:2:30:10

The code works as follows:

ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 : Remove adapters
 LEADING:3, TRAILING:3  Remove leading and trailing low-quality bases
 MINLEN:36 : Drop reads shorter than 36bp:
-threads : Set the number of threads: 
The input  is the forward (ERR2036629_1.fastq.gz) and reverse (ERR2036629_2.fastq.gz) strand reads and it generates as an output paired ERR2036629_FP.fastq ERR2036629_RP.fastq (P1, P2) and unpaired ERR2036629_FUP.fastq ERR2036629_RUP.fastq\  (S1, S2)  trimmed reads, which will then be used in the next analyses.

# RNA Quality Assesment

As we analysed a whole genome for identifying genes, these are not enough to understand how the organism survive on extreme conditions. To analyse how the organism uses its system for growth, Christel et al conducted growth experiments on Fe2+ containing continous culture and on culture grown on charcopyrite (CuFeS2). A differential expression analysis can be used to understand the role of genes and proteins in each condition for the growth of the organism. The RNA reads are available in the paper which are used for our analysis.

The first step of analysis is to remove illumina adapters from the reads, this can be done using trimmomatic as shown above
After trimming generally, the quality of trimming has to be assessed, FastQC is used for quality assessment with input being the trimmed data from trimmomatics.

The results are kept on different folders to seggregate easily.

The commands used are:

fastqc -t 2 ${input_file}/* -o ${output_files}/

-t sets the number of threads

-o is the output files

From the output ther is a suggestion that reads are  of low-quality, as they do not really agree with all quality criterias.Considering issues with DNA read quality as well,this does not really look surprising. An example of these quality issues are overrepresented sequences, which affect all read files to some extent; in most of them, the results issued an error in FastQC, and the rest showed a warning. Sequence length sections also raise a warning, since all sequences are not of the same length. The following figures illustrate issues with read quality.

![image](https://github.com/Eyongneh/Genom-Analysis-Project-2023/assets/129198915/93385ed7-7f85-4199-929b-67cec7848669)
**Figure 4.Illustration of the per base sequence quality**. 

The x axis represents the position in the read, and the y axis indicates quality. There is drop in quality both at the begining and at the end of the sequence.The decrease in quality towards the end is common in sequencing, and doesen't seem too high. Looking at the lower quality at the beginning of the read, it  can be seen to affect only the first position. Thus we can accept this quality measure.


