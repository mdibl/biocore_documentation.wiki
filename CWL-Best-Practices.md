## Introduction

CWL stands for the Common Workflow Language, and is our primary method of constructing and executing both individual tools and entire pipelines for bioinformatics analysis.  CWL is a robust, portable, and flexible framework that is constantly being updated and improved by a very active development team.  Organizations such as EMBL-EBI, Melbourne Bioinformatics, and Arvados have incorporated this workflow language into their analytical pipelines.  CWL has been specifically designed to meet the requirements of highly data-intensive science, including Bioinformatics, Astronomy, and Machine Learning.

## Links of Interest

The intent of this document is to lay out the guidelines that the Biocore should adhere to when writing CWL code. There is a massive amount of potential design drift that can occur with these scripts, and this described framework will hopefully minimize or eliminate the chance of it happening. Since re-inventing the wheel is a waste of everyones time, below are links to the current documentation by CommonWL, and a few of their close collaborators.

* http://www.commonwl.org/user_guide/rec-practices/
* https://doc.arvados.org/user/cwl/cwl-style.html
* https://docs.sevenbridges.com/docs/create-a-tool

## Biocore Specifics

### Capturing Output Streams
While most documentation marks this as optional, we have decided that it is a required parameter, and must be included in code. For accurate reporting in the programs we use, stderr and stdout are required to be captured.
