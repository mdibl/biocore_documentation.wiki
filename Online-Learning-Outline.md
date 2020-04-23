### Two general classes of knowledge that need to be conveyed to students/researchers getting started in remote computational biology.

### 1. The biology of the system of interest
* Background (literature and previous work in the lab),
  * What is known
  * Open questions
* Types, techniques, and interpretations of genome-scale measurements
  * Current approaches
  * New and emerging technologies

### 2. Computational approaches to addressing the biological questions
* Fundamentals of genomic analysis (primarily that means HTS data analysis)
* Practical aspects of implementing genomic analysis in an efficient and reproducible manner

#### Expanding up these topics:

### 1. The biology of the system of interest
  * Background (literature and previous work)
  * This is largely going to be the major initial work, lead by the “non-computational” faculty mentor
  * While it would be the bulk of the work for a week or two, it can be interleaved with computational skills 
#### * Fundamental areas to cover:
    * What is the fundamental question/problem being addressed?
    * What is the system in which the studies are performed?  Why this system?
    * What kind of data are we collecting and what questions can it answer?  What questions can it NOT answer?
  * What are the auxiliary/additional tests that can address questions NOT ANSWERED by HTS data
  * Introduction to online biology resources/indexes (by Comp Bio people, if needed)

#### Types, techniques, and interpretations of genome-scale measurements
  * High Throughput Sequencing (HTS) techniques and data types
  * Library preparation, variations and implications (paired vs single-end, stranded, general or targeted)
  * Common applications of HTS 
    * Expression measurement/characterization (RNA-seq, polyA-seq, CAGE/SAGE, scRNA-seq)
    * Mutation detection (whole genome sequencing, exome sequencing)
    * Epigenetics (ChIP-seq, ATAC-seq)
  * Alternative technologies (comparative strengths and weaknesses?)
    * qPCR/ddPCR
    * Nanostring
    * Long-read sequencing (PACbio, Nanopore, etc)
  * External resources of existing publicly-accessible genomics measurements 
    * This is a key skill, since meta analysis is likely to be a big goal

### 2. Computational approaches to addressing the biological questions
#### * Fundamentals of genomic analysis (primarily that means HTS data analysis)
  * Focus primarily on RNA-seq and perhaps scRNA-seq
    * Quality control: 
      * why, what, and how
    * Alignment/Quantification
      * Alignment target? 
      * Method for quantification/normalization?
    * Differential expression analysis
      * Pairwise vs series
      * Picking “significance” thresholds and pitfalls
    * Enrichment analysis
      * Threshold vs rank-based
    * Visualization/presentation
  * Additional important topics
    * Mapping results/processes/etc between organisms (mostly model organisms)
      * Ontology
      * Homology/Orthology

#### Practical aspects of implementing genomic analysis in an efficient and reproducible manner
  * Establishing proficiency in unix
    * Command line operations (vs. point-and-click)
    * Understanding (enough of) the file/program/system organization
    * Batch scripting vs. running on demand
  * Rigorous and Robust approaches to analysis
    * Understanding workflow organization and execution 
    * Reusable workflows with Common Workflow Language (CWL), docker containers, and JSON/YAML
    * Version control with git/github
  * Proficiency in cloud computing
    * Remote logins and security
    * Efficient storage/transfer of
      * Input data
      * Necessary auxiliary data (genomes, annotations, etc)
      * Output data (final and possibly intermediary)
    * Best practices
      * Scripting, containers, version control
      * Minimize transfers where possible
      * Back-ups
