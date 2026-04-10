Welcome to the Gen_Analysis_2026 wiki!

PROJECT PLAN
Niphotrichum japonicum is a plant belonging to the clade of Bryophytes (Mosses, hornworts and liverworts). 
This species evolved an exceptional resistance to dry environment and high temperatures for this reason is utilized in the buildings green roof and other green constructions.
This make N japonicum an interesting model of stress resistance evolution.
The objective of this project is to perform a de novo assembly and gene annotation and differential expression analysis of the chromosome 3 of N. japonicum  In order to detect the genes involved in heat shock resistance. 
Half of the moss samples were stressed with high temperatures the other half were used as control. N. japonicum genome will be sequenced and both transcriptomes from stressed plants and controls will be analysed in order to detect differences in the gene expression and find the genes involved in the evolution of stress resilience.   

DATASET
The sample used in this study are three biological replicate of moss as control and three samples stressed for 12 hours at 42 C°. The chromosome 3 of N. japonicum  will be assembled using Nanopore long reads, which will be polished with Illumina short reads. Differential expression analysis will involve mapping Illumina-derived RNA reads from both control and 42 C° treted samples.


  Day                         | Time         | Analysis                      |
 |-------------------------------|--------------|----------------------------|
 |10/4                 | 4      |Project plan                 |
 |11/4                 |    48     |        flye Nanopore assembly                    |
 |13/4                  |     8         |    fastQC + trimmomatic Illumina DNA +  fastQC post trimming |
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

'''

 