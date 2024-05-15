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
 The start of the raw data analysis process to ensure its quality. Here, FastQC was used to assess the quality of the DNA and RNA data. Following quality control, DNA data is already trimmed so only the RNA was trimmed using Trimmomatic, which eliminated the following
1. Adapter sequences
2. The leading and trailing bases with quality score below 20
3. Sequences where the average quality per base is below  in a 4-base wide sliding window wher the quality score drops below 15

FASTQC provides the phred scores for per base sequence quality, per tile sequence quality, per sequence quality scores, per base sequence content, per sequence GC content, per base N content, sequence length distribution, sequence Duplication Levels, Overrepresented sequences, Adapter content.     

The results for Quality check(Fastqc) of Trimmed DNA, Untrimmed RNA and Trimmed RNA given below
 
Per base quality of Trimmed DNA sample(SRR4342129_1)
 
![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/fcb05621-9eba-47be-9f8c-092df9bbef92)


Per base quality of Untrimmed RNA sample(SRR4342137_1)

 ![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/d07e584a-70ea-4ce8-a7bb-f019e2777173)

Per base quality of Trimmed RNA sample(SRR4342137_1P)

![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/ecbc6609-bfc1-4b4d-9920-1ffc8b343d4a)

**Interpretation**
From the images, we can observe that the RNA trimmed and untrimmed data significantly differ in the FASTQC results. In essence, the Q scores are crucial for determining the data's quality. Numerous warnings in the adaptor content and duplication levels for RNA untrimmed data suggest that the quality check failed. The two trimmed samples are of generally acceptable quality, with content similarity and a sequence quality score of about 35–40 showing important strengths. When poor quality data is used for further analysis, many issues arise. For instance, in this case of RNA untrimmed data, there are high levels of duplication and adaptor contents, which can disrupt read mapping and contig assembly and result in excessive amplification during PCR.

**Conclusion**
The DNA that had been trimmed already had sufficient quality. The FastQC analysis revealed that the untrimmed RNA's quality was insufficient for further processing. The read quality is good after trimming and it helps in improved accuracy in gene identification and genomic interpretations. These processes are necessary to comprehend the genetic and metabolic diversity of the bacterioplankton in the dead zone and provide insights into the nutrition cycling under low oxygen conditions.


**Metagenome Assembly**
The purpose of this analysis is to assemble the DNA. Megahit is the bioinformatics tool that is being used here. To acquire a full genome, which is needed for additional analysis to figure out the set of species present in the sample, the forward and reverse trimmed sequences must be assembled.
The parameters used here is kmin-1pass and k-list 69,79,89. The outfiles we get from this is final contigs and intermediate contigs files.

Interpretation:
Through the assembly of this bacterioplankton lineage, we can gain insight into the genetic modifications that enable them to survive in areas with low oxygen levels. Despite their small size, these are very important to the marine ecosystem.They aid in the decomposition of organic materials, which facilitates comprehension of their ecological functions. 146770 contigs, total 169547958 bp, min 100 bp, max 158764 bp, average 722 bp, N50 1269 bp, and L50 29592 bp are the data that were obtained. The comparatively large number of contigs points to a fragmented assembly or complex ecology. This shows the total assembled genomic material and the sum of the lengths of all contigs. The rate to which this length differs from the anticipated genome sizes in your sample can provide information about the completeness of the coverage. The large variation in contig sizes may be a sign of variations in the efficiency of the assembly process throughout the genome.L50 of 29,592 contigs: This number indicates that at least 50% of the genome is made up of 29,592 of the biggest contigs. The low N50 value and high L50 value highlight the assembly's shattered structure even more.

**Conclusion**
The metagenome assemblies produced more contigs of shorter length than the assembly in the paper, despite their success. As anticipated, only one sample was used for each assembly rather than the six DNA sequence files as used in the paper. The assembly's quality is greatly affected by the values chosen for k. Our two DNA samples were assigned the same values as Thrash et al. used in order to guarantee accurate results. Lower k- or k-step values would have required more time to compute, but they might have also resulted in longer average contigs. 

**Assembly Evaluation**
The quality of a genomic assembly is evaluated by Metaquast. It requires many assemblies to function and can be used with or without a reference genome for comparison. The contigs produced by the assembly are compared to reference sequences. Final combined fasta files are the input, and fasta files and html reports on the data are the output.

Interpretation: By ensuring the accuracy of the genetic maps we generate of bacterioplankton, Metaquast enables researchers to more precisely investigate how this lineage can adapt and thrive in low-oxygen environments.They may have metabolic pathways that enable them to endure hypoxia.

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
