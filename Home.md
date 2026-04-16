Welcome to the Gen_Analysis_2026 wiki!

PROJECT PLAN
Niphotrichum japonicum is a plant belonging to the clade of Bryophytes (Mosses, hornworts and liverworts). 
This species evolved an exceptional resistance to dry environment and high temperatures for this reason is utilized in the buildings green roof and other green constructions.
This make N japonicum an interesting model of stress resistance evolution.
The objective of this project is to perform a de novo assembly and gene annotation and differential expression analysis of the chromosome 3 of N. japonicum  In order to detect the genes involved in heat shock resistance. 
Half of the moss samples were stressed with high temperatures the other half were used as control. N. japonicum genome will be sequenced and both transcriptomes from stressed plants and controls will be analysed in order to detect differences in the gene expression and find the genes involved in the evolution of stress resilience.   

DATASET
The sample used in this study are three biological replicate of moss as control and three samples stressed for 12 hours at 42 C°. The chromosome 3 of N. japonicum  will be assembled using Nanopore long reads, which will be polished with Illumina short reads. Differential expression analysis will involve mapping Illumina-derived RNA reads from both control and 42 C° treted samples.

METHODS
The Nanopore long reads from the chromosome 3 of  Niphotrichum japonicum will be assembled with Flye. this process will take around 48 hours then this is our first bottleneck. Contemporarilly I'll perform the quality check of the 2 rans of genomic short reads and 12 transcriptomic short reads 6 from stressed moss 12 hours at 42 C°  hand 6 used as control. Both sequenced with Illumina. The quality check will be carried out with fastQC then if needed I will trim the reads with trimmomatic. After a post trimming quality check. I will proceed with the denovo nanopore assembly polshing with Pilon. This is our second time bottleneck. This procedure will'allow the correction of the error derived by the technology of nanopores. Since we have a high amount of clean DNA short reads will be possible to map multiple times the short reads above all the assembly. The low error rate of illumina sequencing technilogy allows to improve the quality of the assembly. The polished assembly will furtherly be soft masked with Repeatmasker in order to focus in the non repetitive portion of the genome. HiSat2 is the tool that will be used to map the RNA short reads to the soft masked assembly in order to perform the structural gene annotation with BRAKER2. The functional annotation will be done with eggNOGmapper. With BUSCO and QUAST I'll asses the quality evaluation of the assembly then I will proceed with the final step. Using the RNA reads from the transcriptomic samples the comparison of gene expression will be done trough HTseq feature count in UPPMAX and the statistical analysis in local with the R package DESeq2.      

 Data organization:
├── 1_polishing
├── 2_masking
├── 3_gene-prediction
│   ├── BRAKER
│   ├── eggNOGmapper
│   └── HiSat_RNA_mapping
├── 4_assembly-evaluation
│   ├── BUSCO
│   └── Quast
├── 5_differential-expression
├── Code-gen-analy-2026
├── illumina_DNA
├── illumina_RNA
└── Nanopore
    └── flye_run1
     
 


  Day                         | Time         | Analysis                      |
 |-------------------------------|--------------|----------------------------|
 |10/4                 | 4      |Project plan                 |
 |13/4                  |     8         |    fastQC + trimmomatic Illumina DNA +  fastQC post trimming |
 |15/4                 |    48     |        flye Nanopore assembly                    | 
 |14/4                               |    24           |  PILON  + fastQC + trimmomatic Illumina RNA fastQC post trimming|
 |15/4                                |     8          |Repeatmasker      |
 |16/4                                |     1         |     Assembly evaluation Quast and Busco                        |
 |17/4            |   lab-afternoon           |    HiSat2 20 C° sample mapping                        |
 |18/4                                |    1          |  repeat the HiSat2 with sample 2 and 3 20 C° and 1,2,3 40                          |
 |20/4                                |    35          |   Gene structure annotation  with Braker |
 |22/4                                |   20     | Gene functional annotation|
 |24/4                              |     12         |    feature coun    |
 |27/4                               |     variable         |  DeSeq2                      |
 |7/05                               |              |    Analysis conclusion                         |
 |11/5                               |              |   wiki                          |
 |25/11                               |              |  Powerpoint conclusion                          |



 
```mermaid
graph TD;

    A[Illumina DNA reads quality control]-.->|Fast QC|B;
   B[trimming]-.->|Trimmomatic|C;
   C[trimmed DNA reads quality control]-.->|Fast QC|D;
  
   D[Assembly polishing]-.->|Pilon|G;
   E[Nanopore reads assembly]-.->|Flye|D;
   H[Illumina RNA reads quality control]-.->|Fast QC|F;
  
   
   G[Polished assembly repeat soft masking]-.->|Repeatmasker|T;
   T[Soft masked assembly]-.->Q;
   T[Soft Masked assembly]-.->P
   T[Soft Masked assembly]-.->R
   F[trimming]-.->|Trimmomatic|O;
   O[trimmed RNA reads quality control]-.->|Fast QC|Q;
   Q[HISAT2 trimmed RNA reads mapping]-.->|HISAT2|R;
   Q[HISAT2 trimmed RNA reads mapping]-.->|HTseq feature count|I;
   R[Masked assembly gene structure annotation With HISAT2 BAM files]-.->|BRAKER|S;
   S[Functional annotation]-.->|eggNOGmapper|DISCUSSION;
   
  
   
   
   P[Assembly quality evaluation]-.->|Quast|DISCUSSION;
   P[Assembly quality evaluation]-.->|BUSCO|DISCUSSION;
    
    I[Differential expression analysis]-.->|DESeq2|DISCUSSION;
```
Data organization
<img width="289" height="389" alt="immagine" src="https://github.com/user-attachments/assets/54d04d18-b4db-40e1-bb90-9ccb7020c1a0" />


