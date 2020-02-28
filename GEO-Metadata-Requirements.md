## Introduction
There exist a couple key requirements that need to be met when storing experimental data in the GEO Archive. This guide is (for now) specific to RNA-seq. It will be updated with additional information when needed. The requirements are:
* #### a Metadata spreadsheet
The metadata sheet is comprised of descriptive information related to the overall study, including individual samples, all protocols followed, and references to both raw and processed data files. This is primarily what this document will act as a guide to, as the other required components are handled by the Biocore.

* #### Processed data files
Data on which the conclusions in the related manuscript are based. This does not mean standard alignment files, but data for features of interest. These features can be genes, transcripts, exons, miRNA, or another genetic entity. There generally are either:
* ##### raw counts of sequencing reads
* ##### normalized abundance measurements, meaning output from edgeR, DESeq, etc
* #### Raw data files
