## Description of Project Experimental Design/Workflow
We are working with data obtained from Candida albicans (commensal yeast) grown in thiamine deplete (Thi-) and replete (Thi+) conditions to induce stress/virulence. 

- This is paired end data obtained from biological triplicates A, B and C.
- A1/B1/C1 all represent data from replicates/isolates grown in (Thi+) and A2/B2/C2 represent data from replicates/isolates grown in (Thi-).
- _1 & _2 are read pairs.
- Files with which I'll be working: WTC1_1.fq, WTC1_2.fq, WTC2_1.fq, WTC2_2.fq<br>
_

## Workflow
1. Files (WTC1_1.fq, WTC1_2.fq, WTC2_1.fq, WTC2_2.fq) were analyzed by FastQC Report and cleaned accordingly using trimmomatic (removing sporadic base calling in the first ~17 bp of reads and adapter contamination, sequence duplication levels were deemed unproblematic at the levels reported and ignored).
   
  a. Scripts used to generate the FastQC Report .html files:

- [WTC1_1 FastQC Script](Scripts/FastQC/WTC1_1_fastqc.sbatch)<br>
- [WTC1_2 FastQC Script](Scripts/FastQC/WTC1_2_fastqc.sbatch)<br>
- [WTC2_1 FastQC Script](Scripts/FastQC/WTC2_1_fastqc.sbatch)<br>
- [WTC2_2 FastQC Script](Scripts/FastQC/WTC2_2_fastqc.sbatch)<br>
 <br>
 
  b. FastQC Report files (.pdf format):<br>
  
- [WTC1_1 FastQC Report](Files/Input_FastQC/WTC1_1_FastQC_Report.pdf)<br>
- [WTC1_2 FastQC Report](Files/Input_FastQC/WTC1_2_FastQC_Report.pdf)<br>
- [WTC2_1 FastQC Report](Files/Input_FastQC/WTC2_1_FastQC_Report.pdf)<br>
- [WTC2_2 FastQC Report](Files/Input_FastQC/WTC2_2_FastQC_Report.pdf)<br>
  <br>
  
  c. Trimmomatic scripts: <br>
  
* [WTC1 Trimmomatic Script](Scripts/Trimmomatic/WTC1_trim.sbatch)<br>
* % reads lost cleaning = 3.03% for WTC1_1.fq and WTC1_2.fq<br>
 
* [WTC2 Trimmomatic Script](Scripts/Trimmomatic/WTC2_trim.sbatch)<br>
* % reads lost cleaning = 3.54% for WTC2_1.fq and 5.05% for WTC2_2.fq<br>
 <br>

  d. These scripts generated files:<br>
 
- WTC1_1_paired.fq<br>
- WTC1_1_unpaired.fq<br>
- WTC1_2_paired.fq<br>
- WTC1_2_unpaired.fq<br>

- WTC2_1_paired.fq<br>
- WTC2_1_unpaired.fq<br>
- WTC2_2_paired.fq<br>
- WTC2_2_unpaired.fq<br>
 <br>
 
  e. Options used and rationale:<br>
* HEADCROP:17 - Removes the first 17 bases of every read, as per-base sequence content was uneven up to roughly this position.<br>
ex.<br>
Before HEADCROP:<br>
![Per-base Sequence Content Before Trimming](Images/Trimmomatic/Headcrop_example.jpg)<br>

After HEADCROP:<br>
![Per-base Sequence Content Before Trimming](Images/Trimmomatic/Headcrop_example2.jpg)<br>

* TRAILING:15 - Removes bases from the 3' end of a read while their quality score is below 15, stopping at the first base at or above the threshold; quality of base calls before position 135 were acceptable and did not require trimming with this command.<br>
ex.<br>
Before TRAILING:<br>
![Per-base Sequence Content Before Trimming](Images/Trimmomatic/Trailing_example2.jpg)<br>

After TRAILING:<br>
![Per-base Sequence Content Before Trimming](Images/Trimmomatic/Trailing_example2.jpg)<br>

* ILLUMINACLIP:$loc_adapters:2:30:10 - Trims Illumina adapter sequence from reads, using the adapter sequences in TruSeq3-PE.fa. The numbers set the seed mismatch allowance (2), the palindrome clip threshold for paired-end adapter read-through (30), and the simple clip threshold (10). Should resolve any adapter content.<br>
* SLIDINGWINDOW:4:15 - Scans along the read with a sliding window, cutting the read once the average quality within the window falls below a threshold; 4 is the window size in bases and 15 is the quality threshold.<br>
* MINLEN:75 - Discards a read entirely if it is shorter than 75 bases after all other trimming steps have been applied.<br>
* ORDER OF COMMANDS MATTERS! Trimmomatic applies steps in the order given. MINLEN should come last, so that length filtering is applied to the final trimmed read.<br>
 _
 <br>
 <br>

2. Cleaned files were then analyzed again via FastQC Report and their effectiveness assessed. After analysis, trimmomatic results were deemed sufficient to proceed with workflow (minor adapter contamination remained, sequence duplication levels were deemed unproblematic at the levels reported and ignored). Only paired.fq files/trimmomatic outputs were considered.

  a. Scripts used to generate the FastQC Report .html files:

- [WTC1_1 Paired Trimmomatic Output Script](Scripts/FastQC/WTC1_1_paired_fastqc.sbatch)<br>
- [WTC1_2 Paired Trimmomatic Output Script](Scripts/FastQC/WTC1_2_paired_fastqc.sbatch)<br>
- [WTC2_1 Paired Trimmomatic Output Script](Scripts/FastQC/WTC2_1_paired_fastqc.sbatch)<br>
- [WTC2_2 Paired Trimmomatic Output Script](Scripts/FastQC/WTC2_2_paired_fastqc.sbatch)<br>
 <br>

  b. FastQC Report files (.pdf format): <br>

- [WTC1_1 Trimmed FastQC Report](Files/Trimmed_FastQC/WTC1_1_paired_FastQC_Report.pdf)<br>
- [WTC1_2 Trimmed FastQC Report](Files/Trimmed_FastQC/WTC1_2_paired_FastQC_Report.pdf)<br>
- [WTC2_1 Trimmed FastQC Report](Files/Trimmed_FastQC/WTC2_1_paired_FastQC_Report.pdf)<br>
- [WTC2_2 Trimmed FastQC Report](Files/Trimmed_FastQC/WTC2_2_paired_FastQC_Report.pdf)<br>
_
 <br>
 <br>
 
3. Aligned reads to C. albicans reference genome assembly ASM18296v3 from NCBI (fasta file GCF_000182965.3_ASM18296v3_genomic.fna) using bowtie2/2.5.4 and samtools/1.24

  a. First, we built an index to run the alignment using this UNIX command on the Georgetown University HPC cluster:
  
qo8@m12-base1-4 $ bowtie2-build GCF_000182965.3_ASM18296v3_genomic.fna C_alb
 <br>

  b. Index files generated:<br>
  
- C_alb.1.bt2<br>
- C_alb.2.bt2<br>
- C_alb.3.bt2<br>
- C_alb.4.bt2<br>
- C_alb.rev.1.bt2<br>
- C_alb.rev.2.bt2<br>
 <br>

  c. After index construction, trimmed reads were aligned and put into SAM format using the scripts below:<br>
  
- [WTC1 Alignment Script](Scripts/bowtie2/RNAseq_bowtie2_WTC1.sbatch)<br>
- [WTC2 Alignment Script](Scripts/bowtie2/RNAseq_bowtie2_WTC2.sbatch)<br>
 <br>
 
  d. Scripts generated files:<br>
  
- WTC1.sam<br>
- WTC2.sam<br>
_
 <br>
 <br>

4. SAM files were converted to BAM files for more efficient analysis using samtools/1.24. After conversion to BAM format, files were sorted and indexed.<br>

  a. UNIX commands used for conversion from SAM to BAM format:<br>

- qo8@m12-base1-4 $ samtools view -S -b WTC1.sam > WTC1.bam<br>
- qo8@m12-base1-4 $ samtools view -S -b WTC2.sam > WTC2.bam<br>
 <br>

  b. Files generated from these commands:<br>

- WTC1.bam<br>
- WTC2.bam<br>
 <br>

  c. UNIX commands used for the sorting of BAM files:<br>

- qo8@m12-base1-4 $ samtools sort WTC1.bam -o WTC1.srt.bam<br>
- qo8@m12-base1-4 $ samtools sort WTC2.bam -o WTC2.srt.bam<br>
 <br>

  d. Files generated from these commands:<br>
 <br>

WTC1.srt.bam<br>
* Concordant alignment rate (exactly one time) = 89.01%<br>
 <br>
 
WTC2.srt.bam<br>
* Concordant alignment rate (exactly one time) = 89.41%<br>
 <br>
 
  e. UNIX commands used for the indexing of BAM files:<br>
 <br>

- qo8@m12-base1-4 $ samtools index WTC1.srt.bam<br>
- qo8@m12-base1-4 $ samtools index WTC2.srt.bam<br>
<br>
* This SAM to BAM conversion can also be included in and written into the scripts used to generate the SAM files without going through the intermediate UNIX commands described in this step of the workflow.
_
 <br>
 <br>

5. Sorted BAM files were used to generate per-gene read counts using htseq-count (HTSeq) run from a conda environment. Counts were made against the C. albicans annotation file GCF_000182965.3_ASM18296v3_genomic.gtf from NCBI (same assembly used for the bowtie2 index in step 3).

  a. Scripts used to generate count files:<br>
[WTC1 htseq-count Script](Scripts/htseq/WTC1_htseq-count.sbatch)<br>
[WTC2 htseq-count Script](Scripts/htseq/WTC1_htseq-count.sbatch)<br>
 <br>

  b. Options used and rationale:
* -r pos: input BAM files are position-sorted (see step 4c)
* -s no: data is not from a strand-specific protocol; the htseq-count default (-s yes) would discard roughly half of all reads
* -t exon: counts reads overlapping features labeled "exon" in column 3 of the GTF
* -i gene_id: groups exons belonging to the same gene using the gene_id attribute, so counts are reported per gene
 <br>

  c. Scripts generated files:<br>

- WTC1.htseq<br>
- WTC2.htseq<br>
 <br>

  d. Summary of counting results:<br>

WTC1_htseq-count<br>
- 20123585 alignment record pairs processed<br>
- __no_feature	325790<br>
- __ambiguous	269578<br>
- __too_low_aQual	1245864<br>
- __not_aligned	253960<br>
- __alignment_not_unique	0<br>
 <br>

WTC2_htseq-count<br>
- 19684786 alignment record pairs processed<br>
- __no_feature	357846<br>
- __ambiguous	267917<br>
- __too_low_aQual	1206192
- __not_aligned	304125<br>
- __alignment_not_unique	0<br>
 <br>

e. Output format: each file is a two-column table of gene ID and read-pair count, followed by the five special counters listed above. These count tables are the input for differential expression analysis between the Thi+ (WTC1) and Thi- (WTC2) conditions.<br>
 _
  <br>
  <br>

6. Count files from all six samples (biological triplicates A, B and C in both Thi+ and Thi- conditions, count files from A1, A2, B1 and B2 were generated by peers using a similar workflow to that documented in steps 1-5) were used for differential expression analysis in R using DESeq2. Analysis was run locally in RStudio rather than on the HPC cluster.

  a. R script used for the full analysis:<br>
  [DESeq2 R Script](Scripts/DESeq2/calb_DESeq_script_FINAL.R)<br>
    <br>

b. Packages used:<br>

* DESeq2 - normalization, dispersion estimation and differential expression testing<br>
* apeglm - log2 fold change shrinkage<br>
* EnhancedVolcano - volcano plot<br>
* ggplot2/tidyverse - PCA plot and data handling<br>
* mygene - retrieval of gene names from NCBI Gene IDs (species taxid: 237561)<br>
 <br>

c. Import and pre-processing:<br>
 
* htseq-count files were read directly with DESeqDataSetFromHTSeqCount(), which automatically excludes the five special counters (__no_feature, __ambiguous, __too_low_aQual, __not_aligned, __alignment_not_unique) reported in step 5d.<br>
* design = ~ condition<br>
* Pre-filtering: genes with fewer than 10 total reads across all samples were removed, leaving 6,070 genes for testing.<br>
* relevel(dds$condition, ref = "TH_") sets Thi+ as the reference level, so a positive log2 fold change indicates higher expression in the Thi- (thiamine deplete) condition.<br>
 <br>

d. Quality control and PCA:<br>
 
* Counts were variance-stabilized with varianceStabilizingTransformation(blind = TRUE) before PCA. Raw counts cannot be used because their variance scales with expression level, which would allow a small number of highly expressed genes to dominate the plot.<br>
* PCA was computed on the 500 most variable genes (plotPCA default, ntop = 500):<br>
![PCA plot of Thi+ and Thi- samples](Images/DESeq2/TH-vTH+_pcaplot.png)<br>
* PC1 accounts for 88% of total variance and PC2 accounts for 9%.<br>
* Treatment separates cleanly along PC2: all three Thi+ replicates fall above zero and all three Thi- replicates fall below zero, with no overlap between groups.<br>
* PC1, the dominant axis, does not correspond to treatment. One Thi+ and one Thi- sample sit at the far left of the axis while the remaining four cluster at the right, a pattern consistent with a difference in replicates rather than with the thiamine condition.<br>
 <br>

f. Differential expression testing:<br>
 
* DESeq2 was run on the filtered dataset.<br>
* Log2 fold changes were shrunk with lfcShrink(type = "apeglm") on the coefficient condition_NTH_vs_TH_. Shrinkage pulls the fold-change estimates of low-count, high-variance genes toward zero, which improves ranking and visualization without changing the p-values.<br>
* Full results for all 6,070 genes, ordered by adjusted p-value:<br>
[All Genes (Excel Format for Download)](Files/DESeq2/calb_TH-_v_TH+_allgenes.xls)<br>
 <br>

  g. Volcano plot:<br>

![Volcano plot, Thi- vs Thi+](Images/DESeq2/volcano_TH-vTH+.png)<br>
 
* Thresholds: padj < 0.05 and |log2 FoldChange| > 1 (at least a two-fold change).<br>
* Each point is one gene. The x-axis is log2 fold change (effect size and direction) and the y-axis is -log10(padj), so more significant genes appear higher on the plot.<br>
* Genes passing both thresholds are shown in red; genes passing only the fold-change threshold are green; genes passing neither are grey.<br>
* The plot is strongly asymmetric. All genes passing both thresholds are upregulated in Thi-, with no significantly downregulated genes, so the response to thiamine depletion under these conditions is almost entirely induction rather than repression.<br>
 <br>

h. Significant differentially expressed genes and local interpretation:<br>
 
* Filtering the shrunken results for padj < 0.05 and |log2 FoldChange| > 1 returned 13 genes out of 6,070 tested.<br>
* Gene names were retrieved with mygene::queryMany() against NCBI species taxid: 237561 (C. albicans SC5314), with duplicate rows removed.<br>
* Table including annotations for the 13 differentially expressed genes:<br>
[Significant DEGs with Annotations (Excel Format for Download)](Files/DESeq2/DE_gene_annotation_info.xls)<br>
* UniProt and the Canadida Genome Database were used to further identify and determine predicted biological functions provided in the table.<br>
* Predicted functions of the 13 DEG indicate transcriptional upregulation of thiamine and vitamin B6 biosynthesis genes in response to thiamine starvation.<br>
* The three most upregulated genes (log2 fold changes 11.5766428 (THI4), 9.30517452 (THI13), 8.17599004(hypothetical thiaminase-2/PQQC domain-containing protein)) are involved in thiamine biosynthesis and metabolic processes.<br>
* Four of the genes (THI4, THI6, THI13 and THI20) upregulated are directly involved in thiamine biosynthesis.<br>
* THI6 and THI4 appear involved in synthesis of the thiazole component of thiamine while THI20 and TH13 appear to synthesize the pyrimidine component.<br>
* Three other genes (SNZ1, SNO1, FCY24) were involved in the vitamin B6 biosynthesis and import pathways, specifically pyridoxal 5'-phosphate, pyridoxal, pyridoxine and pyridoxamine.<br>
* Two genes have uncharacterized proteins have hypothesized transmembrane transport and amino acid transmembrane transport activity.<br>
* Another uncharacterized gene encodes a putative spermidine transporter<br>
* ERG20 is involved in the process of ergosterol biosynthesis.<br>
 _
  <br>
  <br>

7. Gene Ontology and Overall Biological Interpretation:<br>

* Gene Ontology Results via https://pantherdb.org/ (ID list, Candida albicans, statistical overrepresentation test, GO biological process complete):<br>
[PANTHER Analysis Results (PDF Format)](Images/Gene_Ontology/PantherGO-RNAseq.pdf)<br>

Gene ontology analysis performed using PANTHER showed results consistent with the local interpretation. PANTHER indicates that the set of DEGs contains all four C. albicans thiamine biosynthesis genes, five of the six genes involved in thiamine metabolic processes, two of the five genes involved in pyridoxal 5′-phosphate biosynthesis and two of the six genes involved in vitamin B6 metabolism. This supports the local interpretation that the predicted functions of the 13 DEGs indicate transcriptional upregulation of thiamine and vitamin B6 biosynthesis genes in response to thiamine starvation. Because fold changes were calculated with the thiamine-deplete condition normalized to the thiamine-replete condition, positive values represent induction under starvation, so this direction is as expected.<br>

In the absence of thiamine, C. albicans upregulates the complete annotated thiamine biosynthetic pathway, covering both the pyrimidine moiety (THI13, THI20) and the thiazole moiety (THI4, THI6). The response also extends to vitamin B6 biosynthesis (SNZ1, SNO1) and transport (FCY24, a thiamine-regulated high-affinity carrier for pyridoxine, pyridoxal and pyridoxamine). This is not incidental co-regulation as in fungi, unlike bacteria, the thiamine pyrimidine (HMP-P) is synthesized from pyridoxal 5′-phosphate and an active-site histidine by the THI5-family enzyme [(Lai et al. 2012)](References.md), of which THI13 is the C. albicans representative. Pyridoxal 5′-phosphate is therefore a direct substrate for thiamine biosynthesis in this organism. Thiamine pyrimidine synthesis thus consumes pyridoxal 5′-phosphate, which accounts for the coordinate induction observed. The cell simultaneously increases HMP-P synthase expression, pyridoxal 5′-phosphate production, and B6 uptake from the environment to supply this step in thiamine biosynthesis. Additionally, SNZ1 and SNO1 family genes are known to be co-regulated with the thiamine regulon in yeast and fungi so their induction likely reflects shared transcriptional control alongside metabolic requirement [(Rodríguez-Navarro et al. 2002)](References.md).<br>
   
Two of the genes encoding uncharacterized proteins (CAALFM_C302870CA and CAALFM_CR09350CA) are also located immediately adjacent to/have systematic names consecutive with CAALFM_C302860WA/THI6 and CAALFM_CR09360WA/FCY24 respectively, which may indicate shared regulatory control. Lastly, two genes which have uncharacterized proteins have hypothesized transmembrane transport and amino acid transmembrane transport activity. Another uncharacterized gene encodes a putative spermidine transporter which have demonstrated promiscuity and an ability to transport thiamine in other Candida species [(Donovan et al. 2018)](References.md). These could be essential in the transport of further necessary compounds for thiamine biosynthesis into the cell.<br>
   
The narrowness of this response supports its interpretation as a targeted metabolic adjustment: only 13 of 6,070 tested genes (0.21%) passed both significance thresholds, and no genes were significantly downregulated. A general stress response would be expected to produce repression of growth-associated genes alongside induction of stress genes, and that pattern is absent here.<br>
 <br>

## Future Directions

RT-qPCR would be a useful tool for confirming our RNA-seq data and interpretation. By measuring a subset of the 13 significant genes against a stably expressed reference, we can verify that the fold changes observed by RNA-seq reflect transcriptional induction rather than error in or artifacts of library prep, indexing, alignments or sorting. 

Three categories of gene would be informative for analysis. THI4 has a log2 fold change of 11.58, corresponding to roughly a 3,000-fold increase in expression which reflects the largest effect in the dataset. A change of this magnitude should be recognized by any method, so failure to reproduce it would indicate a systemic problem with library preparation or read assignment and would call all of our results into question. ERG20, with the smallest significant fold change, tests the other way. Genes near the significance threshold are where false positives concentrate, so secondary verification of their significance is especially valuable. Finally, the four uncharacterized proteins have no functional annotation supporting their inclusion unlike the thiamine or pyridoxal 5′-phosphate genes, meaning the data alone are the basis for calling them differentially expressed. RT-qPCR would provide independent evidence for the genes about which we currently know the least.

Running RT-qPCR on ERG20 is important for a second reason. Nutrient starvation has been documented as a trigger for the transition from commensal to pathogenic physiology in C. albicans, raising the question of whether thiamine depletion induces virulence-associated genes alongside the biosynthetic response [(Mayer et al., 2013)](References.md). ERG20 is the only gene in the significant set with a plausible or readily apparent connection to this question. It encodes farnesyl pyrophosphate synthase which can be dephosphorylated to farnesol, the quorum-sensing molecule that suppresses the yeast-to-hypha transition in C. albicans, or directed toward ergosterol biosynthesis [(Song et al., 2025; Wang et al., 2016; Choy et al., 2024; Prakash et al., 2026; Nickerson et al., 2024)](References.md). Increased ERG20 expression raises intracellular farnesyl pyrophosphate levels, but these data cannot determine how that farnesyl pyrophosphate is partitioned between the two pathways. This is especially important as both pathways correspond to different outcomes. Increased farnesol would be expected to suppress filamentation and pathogenicity, while increased ergosterol biosynthesis would alter membrane composition without directly affecting fungal growth [(Song et al., 2025; Wang et al., 2016; Choy et al., 2024; Prakash et al., 2026; Nickerson et al., 2024)](References.md). Measuring farnesol and ergosterol levels under thiamine-deplete conditions would resolve this. This question also has potential clinical relevance, since ergosterol biosynthesis is already a target of antifungals [(Song et al., 2025; Choy et al., 2024)](References.md). If nutrient limitation alters ergosterol content, antifungal susceptibility in nutrient-restricted host niches may differ from what standard in vitro testing predicts.

It should be noted again that ERG20 has the smallest effect size in the significant set, so any interpretation built on it is correspondingly tentative, and confirming the change by RT-qPCR is a prerequisite for pursuing it further.
