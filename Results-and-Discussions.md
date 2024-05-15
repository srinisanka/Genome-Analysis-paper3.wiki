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
 
Per base quality of Trimmed DNA sample(SRR4342129_1)
 
![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/91c4d963-d2a5-4880-8fe0-b51d73e5d1d

Per base quality of Untrimmed RNA sample(SRR4342137_1)

 ![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/d07e584a-70ea-4ce8-a7bb-f019e2777173)

Per base quality of Trimmed RNA sample(SRR4342137_1P)

![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/ecbc6609-bfc1-4b4d-9920-1ffc8b343d4a)

**Interpretation**
_1. What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?_
This text-based file consists of sequences of four lines each. These four lines contain: the sequence identification; the raw sequence letters; the sequence identifier that appears in the first line followed by a "+".
The quality is stored in ASCII characters, where each character corresponds to a different Q score. The forward and backward reads are indicated by a 1 and a 2, respectively, in the sequence title.

_2. What is read preprocessing?_
This process involves preparing raw sequencing reads for downstream analysis by improving their quality and usability for further analysis. This process involves Quality check, Trimming, Quality reassessment etc.

_3. What parameters are of interest when looking into read quality?_
When evaluating the sequencing read quality, several important factors must be considered.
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
3. Increasing Accuracy of Alignment Etc.

_6. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?_
Issues in my RNA untrimmed data:
variation over the course of the sequence from a balanced base composition.
GC content per sequence: Improper amplification
Duplication levels: Could be a sign of excessive PCR amplification 
Content of the adapter may interfere with contig Assembly and read mapping.
These are the issues that the further analysis faces.

_7. How many reads have been discarded after trimming?_
The RNA before trimming sums up to a total of 13,04,686 sequences, which is reduced to 8,28,568. On the whole 4,76,118 sequences have been discarded.

_8. How can this affect your future analyses and results?_
Eliminating the adapters and bad base cells would improve the results. It would produce more accurate and less likely to be incorrect outcomes. The quantity and quality of reads so have trade-offs. The result would to contain most of the readings even if a significant amount of the data were eliminated. Consequently, it shouldn't have a major negative impact on the analyses.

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
The purpose of this analysis is to assemble the DNA. Megahit is the bioinformatics tool that is being used here. To acquire a full genome, which is needed for additional analysis to figure out the set of species present in the sample, the forward and reverse trimmed sequences must be assembled.
The parameters used here is kmin-1pass and k-list 69,79,89.


**Assembly Evaluation**
The quality of a genomic assembly is evaluated by Metaquast. It requires many assemblies to function and can be used with or without a reference genome for comparison. The contigs produced by the assembly are compared to reference sequences. Final combined fasta files are the input, and fasta files and html reports on the data are the output.

**Binning**
Following assembly, the organisms in the sample must be identified and sorted into different bins according to how similar they are. For this study, the software  Metabat was used, which integrates empirical probabilistic distances of tetranucleotide frequency and genome abundance. Fasta files were used as the input and the output, respectively. There were 26 bins produced.

Bins | Contigs
-- | --
Bin_12 | 200
Bin_10 | 156
Bin_1 | 247
Bin_14 | 224
Bin_13 | 237
Bin_11 | 62
Bin_17 | 136
Bin_15 | 190
Bin_16 | 200
Bin_20 | 61
Bin_19 | 266
Bin_18 | 353
Bin_22 | 51
Bin_2 | 587
Bin_25 | 102
Bin_23 | 318
Bin_3 | 235
Bin_21 | 696
Bin_26 | 330
Bin_5 | 85
Bin_6 | 304
Bin_4 | 266
Bin_7 | 514
Bin_9 | 98
Bin_8 | 506
Bin_24 | 1840
Total | 8264

**Binning Evaluation**
CheckM provides a range of tools for assessing genome quality while working with metagenomes. It gives you a rough taxonomic ID, calculates the completeness and contamination, and provides you with a number of basic genome/bin statistics.

![Capture](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/4dbcbaa6-ef32-49df-bef6-0fbf5055ed6b)


**Annotation**
Numerous methods for annotating bacterial genomes are included in the Prokka tool pipeline. It combines structural and functional annotation by predicting and identifying genetic components encoded in the genome[7]. This application uses fasta files as input and outputs gff files among other things.The following were the parameters used:

--kingdom: although archaea was specified in the identical circumstances, bacteria is the default value.
--prefix: output file name.

**Phylogenetic Placements**
Phyloplan is a program that uses information from the entire genome to reconstruct phylogenetic trees with a high degree of precision and resolution. It is especially advised for metagenomic analyses.
![Phylogency](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/a20a18ed-53b0-4420-a5ac-a9fb6aa9c856)

**BWA Mapping**
As long as low-divergent sequences lack an exon-intron structure, they can be mapped using BWA against a reference genome. It will be widely used in these labs for a number of purposes, including mapping reads against assembled genomes. We used the most recent approach, BWA-MEM, which is generally recommended for high-quality queries due to its speed and accuracy. Local alignment is achieved by the BWA-MEM algorithm. Multiple primary alignments for different portions of the query sequence could be produced by it. This is a necessary feature for long sequences. But other tools don't work with split alignments, like Picard's markDuplicates.

**Expression Analysis**
Once RNA reads have been mapped to a reference, you may want to determine the number of reads that map to distinct genomic features (genes) or to a particular contig, for example. That's a crucial step in performing a differential expression study and examining the expression of specific genes.
