## flye assembly using pacbio  

### E.coli pacbio RS-II seqencing data  

A test run was carried out using, E.coli pacbio RS-II sequencing data.  

```bash 
module load flye/2.3.7

flye --pacbio-raw ../raw_data/E.coli_PacBio_40x.fasta --out-dir out_pacbio --genome-size 5m --threads 32  
```  

where it used the fasta sequences created by converting `bas.h5` file to FASTA format.  


which created  
``` 
├── flye_assembly.sh
└── out_pacbio
    ├── 0-assembly
    │   └── draft_assembly.fasta
    ├── 1-consensus
    │   ├── consensus.fasta
    │   └── minimap.sam
    ├── 2-repeat
    │   ├── contigs_stats.txt
    │   ├── graph_before_rr.fasta
    │   ├── graph_before_rr.gv
    │   ├── graph_final.fasta
    │   ├── graph_final.gfa
    │   ├── graph_final.gv
    │   ├── graph_paths.fasta
    │   ├── repeats_dump.txt
    │   └── scaffolds_links.txt
    ├── 3-polishing
    │   ├── bubbles_1.fasta
    │   ├── consensus_1.fasta
    │   ├── contigs_stats.txt
    │   ├── edges_aln.sam
    │   ├── minimap_1.sam
    │   ├── polished_1.fasta
    │   ├── polished_edges.fasta
    │   └── polished_edges.gfa
    ├── assembly_graph.gfa
    ├── assembly_graph.gv
    ├── assembly_info.txt
    ├── flye.log
    ├── params.json
    └── scaffolds.fasta  
```  


