# ALLHiC
Phasing and scaffolding polyploid genomes based on Hi-C data 


### Introduction  
The major problem of scaffolding polyploid genome is that Hi-C signals are frequently detected between allelic haplotypes and any existing stat of art Hi-C scaffolding program  links the allelic haplotypes together. To solve the problem, we developed a new Hi-C scaffolding pipeline, called ALLHIC, specifically tailored to the polyploid genomes. ALLHIC pipeline contains a total of 5 steps: prune, partition, rescue, optimize and build. 

### Overview of ALLHiC  
The newly released ALLHiC pipeline contains a total of 5 functions: prune, partition, rescue, optimize and build. Briefly, the prune step removes the inter-allelic links so that the homologous chromosomes are more easily separated individually. The partition function takes pruned bam file as input and clusters the linked contigs based on the linkage suggested by Hi-C, presumably along the same homologous chromosome in a preset number of partitions. The rescue function searches for contigs that are not involved in partition step from original un-pruned bam files and assigned them to specific clusters according Hi-C signal density. The optimize step takes each partition, and optimize the ordering and orientations for all the contigs. Finally, the build step reconstructs each chromosome by concatenating the contigs, adding gaps between the contigs and generating the final genome release in FASTA format.  

![image](https://www.dropbox.com/s/asiaew4y142acmc/ALLHiC-Overview.png?dl=0)



### Citation  

Zhang, X. Ming, R. Tang H. ALLHiC: phasing and scaffolding polyploid genomes based on Hi-C data. Submitted.  
Zhang, J. Zhang, X. Tang, H. Zhang, Q. et al. Allele-defined genome of the autopolyploid sugarcane Saccharum spontaneum L. Nature Genetics, doi:10.1038/s41588-018-0237-2 (2018). 

### Installation
    $ git clone https://github.com/tangerzhang/ALLHiC
    $ cd ALLHiC
    $ chown -R bin/*
    $ cp bin/* ~/bin

### Dependencies
Following is a list of thirty-party programs that will be used in ALLHIC pipeline.   
- [samtools v1.9+](http://samtools.sourceforge.net/)
- [bedtools](http://bedtools.readthedocs.io/en/latest/)


### Running the pipeline

- **Data Preparation**  
    - Closely related 'diploid' species (chromosomal level) with gene annotation
    - Hi-C reads (with some coverage)
    - Contig level assembly of target genome with decent N50 and gene annotation  

- **Identification of allelic contigs based on BLAST results**  
> Blast CDS in target genome to CDS file in close related reference  
> Note: Please modify cds name before running BLAST. The cds name should be same with gene name present in GFF3   

```
$ blastn -query rice.cds -db Bd.cds -out rice_vs_Sb.blast.out -evalue 0.001 -outfmt 6 -num_threads 4 -num_alignments 1
```
> Remove blast hits with identity < 60% and coverage < 80%  
```
blastn_parse.pl -i rice_vs_Bd.blast.out -o Erice_vs_Bd.blast.out -q ../4_rice_alleles/T2/riceT2.cds.fasta -b 1 -c 0.6 -d 0.8 
```
> Classify alleles based on BLAST results
```
classify.pl -i Eblast.out -p 2 -r Bdistachyon_314_v3.1.gene.gff3 -g riceT2.gff3   
```
> After running the scripts above, two tables will be genrated. Allele.gene.table lists the allelic genes in the order of diplod refernece genome and Allele.ctg.table lists corresponding contig names in the same order.   

- **Map Hi-C reads to draft assembly** 
> use bwa index and samtools faidx to index your draft genme assembly  
```
bwa index -a bwtsw draft.asm.fasta  
samtools faidx draft.asm.fasta  
```
> Aligning Hi-C reads to the draft assembly  
```
bwa aln -t 24 draft.asm.fasta reads_R1.fastq.gz > sample_R1.sai  
bwa aln -t 24 draft.asm.fasta reads_R2.fastq.gz > sample_R2.sai  
bwa sampe draft.asm.fasta sample_R1.sai sample_R2.sai reads_R1.fastq.gz reads_R2.fastq.gz > sample.bwa_aln.sam  
```
> Filtering SAM file 
```
PreprocessSAMs.pl sample.bwa_aln.sam draft.asm.fasta MBOI
perl ~/software/script/filterBAM_forHiC.pl sample.bwa_aln.REduced.paired_only.bam sample.clean.sam  
samtools view -bt draft.asm.fasta.fai sample.clean.sam > sample.clean.bam  
```

- **Prune**  
> Next, we will used Allele.ctg.table to prune 1) signals that link alleles and 2) weak signals from BAM files
```  
ALLHiC_prune -i Allele.ctg.table -b sample.clean.bam -r draft.asm.fasta  
```
- **Partition**
> Assign contigs into a pre-defined number of groups (16 groups in this case).
```
ALLHiC_partition -b prunning.bam -r draft.asm.fasta -e AAGCTT -k 16
```
- **Rescue**  
> Assign unplaced contigs into partitioned clusters
```
ALLHiC_rescue -b sample.clean.bam -r draft.asm.fasta -c clusters.txt -i counts_AAGCTT.txt
``` 
- **Optimize**
> ordering and orientation for each group.
```

allhic extract sample.clean.bam draft.asm.fasta --RE AAGCTT
for K in {1..16};do allhic optimize group${K}.txt sample.clean.clm;done
```
- **Build**
> convert tour format to fasta sequences and agp location file
```
ALLHiC_build draft.asm.fasta
```
> This step will output a list of superscaffolds and un-achored contigs. Check groups.asm.fasta file.

### Sample data
> Test data can be found in the following link:
```
https://pan.baidu.com/s/1_EW7N5qOgpa1hdn95LP26A
```

