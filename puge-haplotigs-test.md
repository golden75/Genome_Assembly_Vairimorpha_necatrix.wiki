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

   
### Step 3:   



