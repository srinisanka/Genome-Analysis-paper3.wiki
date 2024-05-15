**Analyses Performed**
*  Reads Preprocessing: Trimming and Quality Check(before and after)
* Metagenome Assembly
* Binning 
* Quality assessment of Assembly and Bins
* Functional Annotation
* Phylogenetic Placement of Bins(Taxonomic ID)
* BWA Mapping
* Expression Analysis of different bins

**Reads Preprocessing** :
 The start of the raw data analysis process to ensure its quality. Here, FastQC was used to assess the quality of the DNA and RNA data. Following quality control, the RNA was trimmed using Trimmomatic, which eliminated the following
1. Adapter sequences
2. The leading and trailing bases with quality score below 20
3. Sequences where the average quality per base is below  in a 4-base wide sliding window wher the quality score drops below 15

The results for Quality check(Fastqc) of Trimmed DNA, Untrimmed RNA and Trimmed RNA given below
 
**Trimmed DNA** 
Per base quality of Trimmed DNA sample(SRR4342129_1)
 
![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/91c4d963-d2a5-4880-8fe0-b51d73e5d1dd)

**Untrimmed RNA**
Per base quality of Untrimmed RNA sample(SRR4342137_1)

 ![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/d07e584a-70ea-4ce8-a7bb-f019e2777173)

**Trimmed RNA(Trimmomatic)**
Per base quality of Trimmed RNA sample(SRR4342137_1P)

![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/ecbc6609-bfc1-4b4d-9920-1ffc8b343d4a)

_1. What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?_
There are four lines in each sequence in this text-based file. The sequence identification, the raw sequence letters, the same sequence identifier as the first line followed by "+" and the quality values (in ASCII characters) for the sequence are all contained in these four lines.
ASCII characters are used to store the quality, and each character represents a unique Q score. The file name of the paired readings is same, but it ends with an indication. The sequence title designates the forward and backward reads, denoted by a 1 and a 2, respectively.

_2. What is read preprocessing?_
This process involves preparing raw sequencing reads for downstream analysis by improving their quality and usability. This process involves Quality check, Trimming, Quality reassessment etc.

_3. What parameters are of interest when looking into read quality?_
When assessing the sequencing read quality, it is imperative to take into account multiple crucial aspects.
1. Base Quality Score
2. Read Length and Distribution
3. Content of GC
4. Sequencing Depth and Coverage
5. Adapter Content
6. Duplication Levels
7. Overrepresented Sequences
8. Quality Distribution Across Reads

_4.How is the quality of your data?_
All the DNA and RNA sequences are of good quality. The Q scores are good for trimmed DNA and RNA. The scores lie between 30 to 40.

_5. How important is read preprocessing for downstream analyses and why?_
For downstream analysis in next-generation sequencing (NGS) workflows, read preparation is essential for a number of reasons.
1. Improving the Quality of Data
2. Improving the Effectiveness of Analysis
3. Increasing Accuracy of Alignment
4. Improvement of Novo Assembly Etc.

_6. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?_
Issues in my RNA untrimmed data:
Deviation from a balaced base composition across the sequence length.
Per sequence GC content: Biased amplification
Duplication levels:May indicate over amplification during PCR 
Adapter content:can interfere with read mapping and contig Assembly
These are the problems caused during subsequent analyses.

_7. How many reads have been discarded after trimming?_
The RNA before trimming sums up to a total of 13,04,686 sequences, which is reduced to 8,28,568. On the whole 4,76,118 sequences have been discarded.

_8. How can this affect your future analyses and results?_

The outcomes would get better if the adapters and poor base calls were removed. It would yield results that are less likely to be inaccurate and more accurate. The results would also be affected by the loss of so much data if there were a smaller transcriptome or fewer expressions. Thus, there are trade-offs between the amount and quality of reads. Should a sizable portion of the data be removed, the output would still contain the majority of the readings. Consequently, the analyses shouldn't be significantly harmed by it.

_9. How is the quality of your data after trimming?_
The quality depends on the Phred scores(Q). Any sequence with a score of 20 is considered a bad quality. In this case, the scores lie in the range of 30-40, which states that the quality of the sequences are good.

_10. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?_
The quality threshold chooses for LEADING:20/TRAILING:20/SLIDINGWINDOW:4:15
LEADING:20  Trims the beginning of each read to remove bases that fall below a quality score of 20.
TRAILING:20 Trims the end of each read to remove bases below a quality score of 20.
SLIDING WINDOW:4:15 Checks the average quality within a sliding window of 4 bases. If the average quality within this window drops below 15, the base at the beginning of the window and all bases following it are trimmed off.

**Conclusion**
The DNA that had been trimmed already had sufficient quality. The FastQC analysis revealed that the untrimmed RNA's quality was insufficient for further processing. The read quality have much improved after trimming. In RNA trimmed data the quality is low in unpaired ends than paired ends.


**Metagenome Assembly**
This analysis is to perform the DNA assembly. The bioinformatic tool used here is Megahit. The forward and reverse trimmed sequence needs to be assembled to obtain a whole genome, which is used for the further analysis to predict the set of species present in the sample.


