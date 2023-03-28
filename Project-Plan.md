# Aim

Leptospirillum ferriphilum is a gram negative chemolithoautotrophic acidophile, a bacteria that lives in acidic, metal-rich environments with mild temperatures, of around 30-40ºC (Christel et al. 2018). This bacteria is an iron oxidiser, which means that it uses ferrous iron (Fe2+) as an electron donor, generating ferric iron (Fe3+); and it can also fixate CO2 as its carbon source (Madigan et al. 2014, Unit 3).

Despit its uniqueness and importance in biomining and bioleaching, there was no complete genome of L. ferriphilum before the study by Christel et al., which means most of its metabolism and its adaptation to these kind of  environments was unknown. A complete genome, together with studies of its transcriptome and proteome, would aid us to study interesting metabolism such as nitrogen fixation, metal resistance, pH homeostasis and oxidative stress management.

**Objective** The main objective of the projrct is to reproduce the analysi on the paper “ Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT”. This includes, to analyse functionally annotate genome and mRNA transcripts to find differential expression in Leptospirillum ferriphilum in order to improve biomining process. Analysis of genome is to understand atmospheric nitrogen fixation and elucidated metabolic systems taking part in energy conservation, carbon fixation, pH homeostasis, heavy metal tolerance, the oxidative stress response, chemotaxis and motility, quorum sensing, and biofilm formation. In the paper mRNA transcript counts and protein concentrations were compared between cells grown in continuous culture using ferrous iron as the substrate and those grown in bioleaching cultures containing chalcopyrite (CuFeS2). This is to study the adaptations to the growth by enhanced production of reducing power, reduced carbon dioxide fixation and heavy metal resistance.

## Methodology

To fulfill the objetcive of the project, two different analyses will be performed. The first one is a de novo genome assembly and annotation, which makes use of genomic data from long-read whole-genome sequencing using PacBio. The fully assembled genome will also be used to infer synteny with a closely-related species. The second analysis is a differential expression analysis, which makes use of paired reads from RNAseq data for the two types of L. ferriphilum cultures.

##  1. Genome Assembly
|s/n| Analysis| Software |Expected running time|
|-|----------|----------|----------|
|1.1|Genome assembly| canu |~ 11.5h (2 cores)|
|1.2|Assembly evaluation | Quast |< 15min (1 core)|
|1.3|Assembly evaluation|MUMmerplot|< 5min (1 core)|
|1.4|Annotation|Prokka|< 5min (2 cores)|
|1.5|Annotation|eggNOGmapper|~ 1h (HMM algorithm)|
|1.6|Synteny comparison*|blastn|< 5 min (1 core)|

_**table1**: PacBio analysis of DNA raw reads_

### 2. RNA Differential expression analysis
| s/n|analysis| Softeware| Expected running time |
| -- | -------- | -------- | -------- |
| 2.1 | Quality check | FastQC |  |
| 2.2 | Reads pre-processing| Trimmomatic| ~ 15min per file, 5 files (2 cores) |
| 2.3 | Quality check|  FastQC |  |
| 2.4 |Mapping and aligning to assembly | BWA, SAMtools | ~ 5h (2 cores) |
| 2.5| Read counting | HTSeq| ~ 8h|
| 2.6| Differential expression analysis| Deseq 2 (R library) | |

**Table 2:** :  Analysis of Illumina transcriptome raw reads### 

### 3 Extra Analysis
Extra analysis can be performed with the availability of time

### Workflow
![flowchart drawio (1)](https://user-images.githubusercontent.com/129198915/228378298-870b5140-b7d5-4881-ad38-4425ebcc1045.png)



### 
