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
3. Sequences where the average quality per base is below  in a 4-base wide sliding window wher the quality score drops below 15[1]

FASTQC provides the phred scores for per base sequence quality, per tile sequence quality, per sequence quality scores, per base sequence content, per sequence GC content, per base N content, sequence length distribution, sequence Duplication Levels, Overrepresented sequences, Adapter content.   [2]  

The results for Quality check(Fastqc) of Trimmed DNA, Untrimmed RNA and Trimmed RNA given below
 
Per base quality of Trimmed DNA sample(SRR4342129_1)
 
![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/fcb05621-9eba-47be-9f8c-092df9bbef92)


Per base quality of Untrimmed RNA sample(SRR4342137_1)

 ![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/d07e584a-70ea-4ce8-a7bb-f019e2777173)

Per base quality of Trimmed RNA sample(SRR4342137_1P)

![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/ecbc6609-bfc1-4b4d-9920-1ffc8b343d4a)

Interpretation:
From the images, we can observe that the RNA trimmed and untrimmed data significantly differ in the FASTQC results. In essence, the Q scores are crucial for determining the data's quality. Numerous warnings in the adaptor content and duplication levels for RNA untrimmed data suggest that the quality check failed. The two trimmed samples are of generally acceptable quality, with content similarity and a sequence quality score of about 35–40 showing important strengths. When poor quality data is used for further analysis, many issues arise. For instance, in this case of RNA untrimmed data, there are high levels of duplication and adaptor contents, which can disrupt read mapping and contig assembly and result in excessive amplification during PCR.

Conclusion:
The DNA that had been trimmed already had sufficient quality. The FastQC analysis revealed that the untrimmed RNA's quality was insufficient for further processing. The read quality is good after trimming and it helps in improved accuracy in gene identification and genomic interpretations. These processes are necessary to comprehend the genetic and metabolic diversity of the bacterioplankton in the dead zone and provide insights into the nutrition cycling under low oxygen conditions.


**Metagenome Assembly**
The purpose of this analysis is to assemble the DNA. Megahit is the bioinformatics tool that is being used here. To acquire a full genome, which is needed for additional analysis to figure out the set of species present in the sample, the forward and reverse trimmed sequences must be assembled.
The parameters used here is kmin-1pass and k-list 69,79,89. The outfiles we get from this is final contigs and intermediate contigs files.[3]

Interpretation:
Through the assembly of this bacterioplankton lineage, we can gain insight into the genetic modifications that enable them to survive in areas with low oxygen levels. Despite their small size, these are very important to the marine ecosystem.They aid in the decomposition of organic materials, which facilitates comprehension of their ecological functions. 146770 contigs, total 169547958 bp, min 100 bp, max 158764 bp, average 722 bp, N50 1269 bp, and L50 29592 bp are the data that were obtained. The comparatively large number of contigs points to a fragmented assembly or complex ecology. This shows the total assembled genomic material and the sum of the lengths of all contigs. The rate to which this length differs from the anticipated genome sizes in your sample can provide information about the completeness of the coverage. The large variation in contig sizes may be a sign of variations in the efficiency of the assembly process throughout the genome.L50 of 29,592 contigs: This number indicates that at least 50% of the genome is made up of 29,592 of the biggest contigs. The low N50 value and high L50 value highlight the assembly's shattered structure even more.

Conclusion:
The metagenome assemblies produced more contigs of shorter length than the assembly in the paper, despite their success. As anticipated, only one sample was used for each assembly rather than the six DNA sequence files as used in the paper. The assembly's quality is greatly affected by the values chosen for k. Our two DNA samples were assigned the same values as Thrash et al. used in order to guarantee accurate results. Lower k- or k-step values would have required more time to compute, but they might have also resulted in longer average contigs. 

**Assembly Evaluation**
The quality of a genomic assembly is evaluated by Metaquast. It requires many assemblies to function and can be used with or without a reference genome for comparison. The contigs produced by the assembly are compared to reference sequences. Final combined fasta files are the input, and fasta files and html reports on the data are the output.[4]

![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/28f6d876-fe63-43b0-a8c9-2aba34922d59)


Interpretation:
 By ensuring the accuracy of the genetic maps we generate of bacterioplankton, Metaquast enables researchers to more precisely investigate how this lineage can adapt and thrive in low-oxygen environments. They may have metabolic pathways that enable them to endure hypoxia.N50: This is relatively low, indicating that half of the total genome is contained in contigs that are 1269 bp or shorter. A higher N50 is generally sought as it indicates a more contiguous assembly.L50: A large number here also points to fragmentation, as it takes nearly 30,000 contigs to cover 50% of the assembly.Might consider using binning strategies to cluster contigs into genome bins, which could then be separately assessed and potentially improve the functional and taxonomic resolution for further analysis.

Conclusion:
Given the source of our reference genomes, it is not surprising that there are so few aligned bases or contigs, according to the evaluation conducted with MetaQuast. We expected low alignment values to the reference genomes since the sample most likely contained uncultivated bacteria. Choosing the reference genomes separately could improve (i.e., yield more alignments) the MetaQuast results. Evaluating the quality of a de novo metagenome from an environment that has not been extensively investigated previously is a difficult task.

**Binning**
Following assembly, the organisms in the sample must be identified and sorted into different bins according to how similar they are. For this study, the software  Metabat was used, which integrates empirical probabilistic distances of tetranucleotide frequency and genome abundance. Fasta files were used as the input and the output, respectively. There were 26 bins produced.[5]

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

Interpretation:
Total Bins and Contigs: There are 8264 contigs in all, spread throughout 26 bins. As little as 51 contigs exist in Bin_22 and as many as 1840 in Bin_24, indicating a significant difference in the amount of contigs per bin.
Large Bins like Bin_24 (1840 contigs) and Bin_21 (696 contigs) imply that the species in your sample may be dominating or extremely prevalent, and that they may have more complex or larger genomes.With only 61 and 51 contigs, respectively, smaller Bins like Bin_20 and Bin_22 may indicate less common species or ones with smaller genomes. Alternatively, these might be incomplete assemblies of organisms that are present in lower abundances or that recover from assembly less effectively.The number and diversity of bins reflect the biodiversity within the sampled environment. More bins generally indicate a more diverse microbial community.

Conclusion:
The binning results provide a structured overview of the microbial diversity in your sample and form the basis for detailed ecological and functional analyses. More bins would have been produced by a better assembly that made use of all DNA sequence data(used only 2 samples), as the average contig lengths and contig coverage would have been higher.



**Binning Evaluation**
CheckM provides a range of tools for assessing genome quality while working with metagenomes that is the completeness and contamination of the bins. It gives you a rough taxonomic ID, calculates the completeness and contamination, and provides you with a number of basic genome/bin statistics.[6]

![Capture](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/4dbcbaa6-ef32-49df-bef6-0fbf5055ed6b)

Interpretation:
We can investigate a wide range of additional genes that allow bacterioplankton to thrive in hypoxic environments by verifying the completeness of the binning. Here, Binning.24 and Binning.4 exhibit 100% and 96.48 completeness, respectively, and Binning.4 exhibits low contamination, demonstrating the high level of assembly in these bins and the presence of DNA from several distinct bacteria.There may be incomplete genomes since some bins, such Binning.25 and Binning.20, are less complete than others. Higher train heterogeneity scores for some bins (Binning.15 and Binning.12) indicate the presence of subspecies within the same bin. The majority of the bins that were acquired appear to be complete and have modest levels of contamination.

Conclusion:
In total, about 50% of the bins are nearly complete.The determination of the lineage prediction is not really achievable just yet because to the generality of the phylogenetic placements and the fact that nothing unexpected has revealed. It would have been beneficial to compare the bin quality with the outcomes of an alternative metagenome binning method if there had been more time.

**Annotation**
Numerous methods for annotating bacterial genomes are included in the Prokka tool pipeline. It combines structural and functional annotation by predicting and identifying genetic components encoded in the genome. This application uses fasta files as input and outputs gff files among other things[7].The following were the parameters used:

--kingdom: although archaea was specified in the identical circumstances, bacteria is the default value.
--prefix: output file name.

Interpretation:
In order to understand how genes interact with other genetic elements and what role they play in bacterioplankton, this procedure adds features to the genome by identifying the genes and assigning them specific functions.This study's gene identification will reveal how they thrive in a marine environment. It was able to recognize the repetitive sections and RNAs in this instance.

Conclusion:
There is a strong correlation between the quantity of CDS in a bin and the number of bases. Since a large number of CDS could not be matched with a particular protein, a substantial portion is speculative. This should be fixed if time permits because it creates a problem for upcoming expression level analysis.

**Phylogenetic Placements**
Using data from the entire genome, Phylophlan tool is used to build the phylogenetic tree. It facilitates comprehension of the evolutionary connections between closely related species.[8] It is especially advised for metagenomic analyses.

![Phylogency](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/a20a18ed-53b0-4420-a5ac-a9fb6aa9c856)

Interpretation:This makes it easier to determine how similar the various bacterioplankton species in the dead zone are to one another.We are able to pinpoint the characteristics that explain how bacterioplankton adjusts to low oxygen levels. Bins with the numbers 9, 10, 12, and 14 have been categorized according to particular taxonomic groups; these groups include the Actinobacteria and Proteobacteria. A sizable number of bins—3, 2, 5, 7, 8, and 9—are identified as SGB and are absent from the database, indicating that these genomes and known genomes may be comparable.These bins stand in for newly discovered species that lack characterization.These can be made better by targeting the sequencing or by taking a different strategy.

Conclusion:
Although it is not as precise as CheckM, this result is more accurate.Inaccurate phylogenetic placement has the ability to distort the perceived abundance of species and lead to conclusions about the microbial composition of DNA samples that have been analyzed that may not be accurate.This implies that the dead zone is unsuitable to the bacteria.



**BWA Mapping**
As long as low-divergent sequences lack an exon-intron structure, they can be mapped using BWA against a reference genome. It will be widely used in these labs for a number of purposes, including mapping reads against assembled genomes. We used the most recent approach, BWA-MEM, which is generally recommended for high-quality queries due to its speed and accuracy. Local alignment is achieved by the BWA-MEM algorithm. Multiple primary alignments for different portions of the query sequence could be produced by it. This is a necessary feature for long sequences. But other tools don't work with split alignments, like Picard's markDuplicates.[9]

Parameters and Interpretation:
Samtools is a group of tools designed to work with alignments stored in the BAM format. It facilitates fast read retrieval from any location, performs sorting, merging, and indexing, and can import and export data in the SAM (Sequence Alignment/Map) format. employed variable. This software will show the expression of the genes in each of the bins by mapping against the RNA readings.[9] Additionally, the fact that our RNA reads come from both oxic and hypoxic conditions will educate us about how the genes are expressed under varied circumstances.

Conclusion:
The RNA Mapping revealed both a very significant variation between the bins and generally low percentages of mapped reads. For the same reasons as previously mentioned, low values are again anticipated when working with metagenomic and metatranscriptomic data. Since the findings of the DNA mapping are required to appropriately interpret the RNA mapped reads, not many conclusions can be made from this.

**Expression Analysis**
Once RNA reads have been mapped to a reference, you may want to determine the number of reads that map to distinct genomic features (genes) or to a particular contig, for example. That's a crucial step in performing a differential expression study and examining the expression of specific genes.[10]

Interpretation:
In this study, RNA-Seq data was analyzed using HTSeq. The counts obtained from this tool aid in comprehending alterations in various environmental circumstances, and studies were able to determine which genes were responsive to oxygen availability (regarding the adaptations in oxic or hypoxic situations).

Few Counts:

![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/71be4c3c-3882-44d7-bdd7-0582f4b4f67b)

![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/4f110048-a0fd-4562-b1e2-f210653703af)

![image](https://github.com/srinisanka/Genome-Analysis-paper3/assets/165164623/9cb41a27-244f-448f-8ae7-9591b4355f96)

**Conclusion**
Two major genetic groups that contribute to adaptations in low-oxygen environments include the SAR406 clade, which is recognized for genes involved in reducing nitrate to ammonia, and the SAR202 clade, which is linked to nitrate and nitric oxide reduction. Furthermore, the ability of Marine Group II Eukaryotes (MGII) to cycle nitrogen allows them to function in oxygen-free settings and adapt to hypoxic conditions.

**References**
1.[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) 
2.[Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) 
3.[Megahit](https://github.com/voutcn/megahit) 
4.[MetaQuast](https://quast.sourceforge.net/docs/manual.html) 
5.[MetaBat](https://bitbucket.org/berkeleylab/metabat/wiki/Home) 
6.[CheckM](https://github.com/Ecogenomics/CheckM/wiki/Introduction) 
7.[Prokka](https://github.com/tseemann/prokka#invoking-prokka) 
8.[Phylophlan](https://github.com/biobakery/phylophlan/wiki) 
9.[BWA](https://bio-bwa.sourceforge.net/bwa.shtml) 
10.[HTSeq](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count)





