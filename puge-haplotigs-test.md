## Purge Haplotigs Tutorial  

### Data Download  

Path: `/home/FCAM/nperera/Tutorial/purge_haplotigs_tutorial`  

```
├── cns_p_ctg.aligned.sd.bam
├── cns_p_ctg.aligned.sd.bam.bai
├── cns_p_ctg.fasta
└── cns_p_ctg.fasta.fai 
```   

### Step 1: Coverage Analysis  

Coverage analysis over your BAM file and use the output to generate a read-depth histogram.  
Should be able to parallelization using `-threads`, but I was not able to do it.  

```bash
module load N_purge_haplotigs/1.0 

purge_haplotigs readhist -b cns_p_ctg.aligned.sd.bam -g cns_p_ctg.fasta
```  

Output will give:  
```
├── cns_p_ctg.aligned.sd.bam.gencov
├── cns_p_ctg.aligned.sd.bam.histogram.png
└── tmp_purge_haplotigs
    ├── MISC
    │   └── cns_p_ctg.aligned.sd.bam.histogram.csv
    ├── purge_haplotigs_readhist.log
    └── STDERR
        ├── gen_histogram.stderr
        └── mpileup.stderr
```  

The `histogram.png` will have two peaks for **haploid** and **diploid** level of coverage.   
![histogram](https://github.com/golden75/Genome_Assembly_Vairimorpha_necatrix/blob/master/images/cns_p_ctg.aligned.sd.bam.histogram.png)

Choose read-depth cutoffs for low read depth, midpoint between the **haploid** and **diploid** peaks, and high read-read-depth cutoff.  
low-cutoff = 10  
midpoint = 70  
high-cutoff = 190  

  
### Step 2:   

In this step it will use the cutoffs and the read depth information, to flag **suspect**' and '**junk**' contigs. 

Contigs are:
*   **suspect** if its outside the __diploid__ level of coverage  
	*  contigs will be analysed in the third step   
*   **junk** if they are mostly abnormal coverage (very load or high)  
	*  contigs will be removed from the assembly  
 
The threashold the contigs flaged as __suspect__ and __junk__ can be changed using `-s` and `-j` flags.   
Also can turn off junking contigs by setting the `-j` flag to a value greater than 100, `-j 101`   

```bash  
purge_haplotigs  contigcov  -i cns_p_ctg.aligned.sd.bam.gencov  -l 10  -m 70  -h 190
```  

This will produce the csv file 
```
├── coverage_stats.csv
```  

   
### Step 3: Purging (identify and remove haplotigs)  
 
```bash
purge_haplotigs purge  -g cns_p_ctg.fasta  -c coverage_stats.csv
```  

This will produce  
```
├── curated.contig_associations.log
├── curated.haplotigs.fasta
├── curated.fasta
├── curated.artefacts.fasta
├── curated.reassignments.tsv
└── tmp_purge_haplotigs
    ├── assembly.4G.mmi
    ├── assembly.fasta
    ├── CONTIGS
    │   ├── 000000F.fasta

    │   └── 000090F.fasta
    ├── COV
    ├── hit_summary.tsv
    ├── minimap2.4G.paf
    ├── minimap2.4G.paf.index
    ├── MISC
    │   └── cns_p_ctg.aligned.sd.bam.histogram.csv
    ├── purge_haplotigs_purge.log
    ├── purge_haplotigs_readhist.log
    ├── STDERR
    │   ├── gen_histogram.stderr
    │   ├── minimap2.idx.stderr
    │   ├── minimap2.stderr
    │   └── mpileup.stderr
    ├── suspects.fasta
    └── TMP_ALN
```  

From the output  
*   **curated.fasta** : Currated new __haploid__ assembly  
*   **curated.haplotigs.fasta**  : reassigned contigs  

> if you run the pipeline on concatenated FALCON_unzip primary contigs + haplotigs  
> *   Then the curated __diploid__ assembly with be 
>       	*   curated.fasta  
>	        *   curated.haplotigs.fasta   

> If you run the pipline on just the FALCON_unzip primary contigs then you will need to add the **FALCON_unzip** haplotigs onto **curated.haplotigs.fasta** for diploid assembly  

  
*   **curated.artefacts.fasta**  : contigs that were flagged as 'junk' based on read-depth information.   
	*   It is assumed that if the reads can not be mapped will to the contigs then they are likely artefactual contigs.   
	*   If the reads map at a depth much greater than the rest of the assembly, then they __organelle__ contigs or __collapsed__ repetitive elements.  
you may keep __organelle__ or __collapsed__ contigs, or you might choose to turn this feature altogether.   

  
*   **curated.reassignments.tsv**  : Tab-seperated file,  
	*   lists all the reassignments that were made as well as the two alignment scores used to determind the reassignments.  
	*   It also lists the contigs that were kept and the contigs that were flagged earlier as 'junk' based on the read-depth information   
  

*   **curated.contig_associations.log**  :  shows the purging order for the contig reassignments   
```
000062F,PRIMARY -> 000071F,HAPLOTIG -> 000072F,HAPLOTIG
                                    -> 000075F,REPEAT
                -> 000086F,HAPLOTIG
```   

	*   000086F and 000071F were identified as haplotigs of 000062F  
	*   Contigs 000072F and 000075F were identified as haplotigs of 000071F   

> __NOTE__ : alignements are not necessarily nested, but it can be used as a reference for furture investigate.  
> Can concatnate these four haplotigs and run then against __mummer__, __delta-filter__ and __mumerplot__ to see how much haplotigs are nested.   

 


