ALLHiC is applicable to a wide range of genomes, including simple diploid genomes. Below are the usage of ALLHiC on scaffolding of a simple diploid genome.

- **Reads alignment** 
> Mapping reads using bwa aln or mem (same as we did in polyploidy)
- **Partition contigs into user pre-defined groups**
```
ALLHiC_partition -b sample.clean.bam -r draft.asm.fasta -e AAGCTT -k 16

Tips: restriction sites (-e) and number of clusters (-k) should be modified accordingly
```
- **Extract CLM file and counts of restriction sites**  
```
allhic extract sample.clean.bam draft.asm.fasta --RE AAGCTT
```
- **Optimize the ordering and orientation for each clusterd group**  
```
allhic optimize sample.clean.counts_AAGCTT.16g1.txt sample.clean.clm
allhic optimize sample.clean.counts_AAGCTT.16g2.txt sample.clean.clm
...
allhic optimize sample.clean.counts_AAGCTT.16g16.txt sample.clean.clm

Tips: These command lines can be run in parallel.
```
- **Get chromosomal level assembly**
```
ALLHiC_build draft.asm.fasta
```
- **Heatmap Plot for assembly assessment**  
```
(a) get group length
perl getFaLen.pl -i groups.asm.fasta -o len.txt
Note: script can be found here (https://github.com/tangerzhang/my_script/blob/master/getFaLen.pl)
grep 'merge.clean.counts_GATC' len.txt > chrn.list
Note: only keep chromosomal level assembly for plotting.
(b) plotting
ALLHiC_plot sample.clean.bam groups.agp chrn.list 500k pdf
```
 