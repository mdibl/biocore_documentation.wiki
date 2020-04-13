## Introduction

CWL stands for the Common Workflow Language, and is our primary method of constructing and executing both individual tools and entire pipelines for bioinformatics analysis.  CWL is a robust, portable, and flexible framework that is constantly being updated and improved by a very active development team, and its founders, CommonWL.  Organizations such as EMBL-EBI, Melbourne Bioinformatics, and Arvados have incorporated this workflow language into their analytical pipelines.  CWL has been specifically designed to meet the requirements of highly data-intensive sciences, including Bioinformatics, Astronomy, and Machine Learning.

## Rationale

The intent of this document is to lay out the guidelines that the Biocore should adhere to when writing CWL code. There is a massive amount of potential design drift that can occur within these scripts, and this described framework will hopefully minimize or eliminate the chance of it happening.

## Biocore Specifics

### Capturing Output Streams
* While most documentation marks this as optional, we have decided that it is a required parameter, and must be included in our code. For accurate reporting in the programs we use, stderr and stdout need to be captured.

* The below code appends the name of the file passed in through input_obj, and writes stdout and stderr logs with the appropriate suffix's

```cwl
stdout: $(inputs.input_obj.basename + "_norm-scanpy_console.txt")
stderr: $(inputs.input_obj.basename + "_norm-scanpy_error.txt")

outputs:
  - id: console_log:
    type: stdout

  - id: error_log:
    type: stderr
```
### Integrated Documentation format
* Each tool should come accompanied with a short Doc, describing its purpose and usage.
* This can be acquired from the tools website, or internal documentation.
* Additionally, there should be a concise label that **briefly** describes the tool.
* While not every parameter in the CWL document needs a doc, each should have a label, outlining its purpose.
* The goal of the above being to assist in portability and ease of use for users.
* Links to full documentation should be included, but anyone should be able to use and understand the CWL code on its own.
* Below you can see the variation between an Doc and label
```cwl
doc: >
    "Scanpy is a scalable toolkit for analyzing single-cell gene expression data built jointly with anndata. 
    It includes preprocessing, visualization, clustering, trajectory inference and differential expression testing. 
    The Python-based implementation efficiently deals with datasets of more than one million cells.
    Link to current documentation: https://scanpy.readthedocs.io/en/stable/"
```
```cwl
label: 'Scanpy norm normalises data per cell'
```
### Docker Integration
* In adhering to the Biocore's focus on building reproducible and portable bioinformatics tools, every CommandLineTool should contain reference to a docker container
* Currently exploring reliable resource(s) for existing tools (biocontainers, dockerhub, etc)
* Will include a guide to Docker container creation and publication
* Elixir certified?
```cwl
hints:
  - class: DockerRequirement
    dockerPull: 'docker pull quay.io/biocontainers/scanpy-scripts:0.2.9--py_0'
```
### Proper I/O Format
* When writing the input and output Command Line parameters for a script it is important to include:
  * An id: helps keep code structured and reduce clutter
  * A default value, if applicable. While care should be taken to avoid hard-coding parameters, it is useful to have commonly used options included, allowing the script to run with a minimal YAML/JSON file
  * position, under inputBinding. Not absolutely necessary.
  * A label or doc that briefly describes the component in question, along with optional parameters.
```cwl
inputs:
  - id: input-format
    type: string
    default: "anndata"
    inputBinding:
      position: 1
      prefix: '--input-format'
    label: 'Input object format [anndata|loom]'
```
### Schema Details
* Description of Schema followed
* License used
* The Copyright Holder(s)
* Author(s)
* Editor(s) (where applicable)
```cwl
$schemas:
  - 'http://edamontology.org/EDAM_1.16.owl'
  - 'https://schema.org/docs/schema_org_rdfa.html'
s:license: "https://www.gnu.org/licenses/gpl-3.0.en.html"
s:copyrightHolder: "MDIBL - MDI Biological Laboratory, 2020"
s:author: "Nathaniel Maki"
```
### Prefixing Output
* Not currently implemented, but ideally each tool would have a prefix associated with it's output, to improve upon identification and classification.

### CWL Example Code
* Below is some sample code demonstrating our standards in practice:

```cwl
class: CommandLineTool
cwlVersion: v1.0

doc: >
    "Scanpy is a scalable toolkit for analyzing single-cell gene expression data built jointly with anndata. 
    It includes preprocessing, visualization, clustering, trajectory inference and differential expression testing. 
    The Python-based implementation efficiently deals with datasets of more than one million cells.
    Link to current documentation: https://scanpy.readthedocs.io/en/stable/"

label: 'Scanpy norm normalises data per cell'

hints:
  - class: DockerRequirement
    dockerPull: 'docker pull quay.io/biocontainers/scanpy-scripts:0.2.9--py_0'

baseCommand: [scanpy-cli, norm]

stdout: $(inputs.input_obj.basename + "_norm-scanpy_console.txt")
stderr: $(inputs.input_obj.basename + "_norm-scanpy_error.txt")

arguments:
  - prefix: '--output'
    valueFrom: $(runtime.outdir)/scanpy_out_dir/

inputs:
  - id: input-format
    type: string
    default: "anndata"
    inputBinding:
      position: 1
      prefix: '--input-format'
    label: 'Input object format [anndata|loom]'

  - id: output-format
    type: string
    default: "anndata"
    inputBinding:
      position: 2
      prefix: '--output-format'
    label: 'Output object format [anndata|loom|zarr]'

  - id: zarr-chunk-size
    type: int
    default: 1000
    inputBinding:
      position: 3
      prefix: '--zarr-chunk-size'
    label: 'Chunk size for writing outputs in zarr format'
  
  - id: export-mtx
    type: string
    inputBinding:
      position: 4
      prefix: '--export-mtx'
    label: 'When specified, use as prefix for exporting mtx files'
  
  - id: show-obj
    type: string
    default: "stdout"
    inputBinding:
      position: 5
      prefix: '--show-obj'
    label: 'Print output object summary info to specified stream [stdout|stderr]'

  - id: save-raw
    type: string
    default: "yes"
    inputBinding:
      position: 6
      prefix: '--save-raw'
    label: 'Save raw data existing raw data [yes|no|counts]'
  
  - id: normalize-to
    type: float
    default: 10000
    inputBinding:
      position: 7
      prefix: '--normalize-to'
    label: 'Normalize per cell nUMI to this number'

  - id: fraction
    type: float
    default: 0.9
    inputBinding:
      position: 8
      prefix: '--fraction'
    label: 'Only use genes that make up less than this fraction of the total
            count in ever cell, only these genes will sum up to the number
            specified by --normalize-to'

  - id: input_obj
    type: File
    inputBinding:
      position: 10
    label: 'Input file in format specified by --input-format'

  outputs:
  - id: output_obj
    type: File
    outputBinding:
      glob: "*."
    label: 'Output file in format specified by --output-format'

  - id: console_log:
    type: stdout

  - id: error_log:
    type: stderr

$schemas:
  - 'http://edamontology.org/EDAM_1.16.owl'
  - 'https://schema.org/docs/schema_org_rdfa.html'
s:license: "https://www.gnu.org/licenses/gpl-3.0.en.html"
s:copyrightHolder: "MDIBL - MDI Biological Laboratory, 2020"
s:author: "Nathaniel Maki"
```
### Links of Interest
Since re-inventing the wheel is a waste of everyones time, below are links to the current documentation by CommonWL, and a few of their close collaborators.

* http://www.commonwl.org/user_guide/rec-practices/
* https://doc.arvados.org/user/cwl/cwl-style.html
* https://docs.sevenbridges.com/docs/create-a-tool

### Notes on "Completeness"
In developing and updating CWL scripts, we have an internal pipeline in which they transition through, based upon "Feature Completeness". By this I mean the measure by which a tool or workflow has reached all our standards, and is considered "done". We have three checkpoints, described below:

#### Dev
* Where all scripts begin, whether writing from scratch or updating an existing implementation
* For general development, adding + streamlining of features
* Layout + UI consistency (follows our design language)
* Accompanying YAML files should also be written at this stage

#### Staging
* Testing platform
* All required inputs/outputs/arguments, etc have been implemented properly
* Error + Console log reporting
* Refinement of features if needed
* Ensure docker integration + software versioning restrictions + metadata inclusion
* Code *MUST* be tested on all platforms, both local hardware (bc-node0* or local workstation) and Amazon Cloud instance.

#### Prod
* The tool/workflow is feature complete and ready to be integrated into a pipeline (or ran standalone)
* At this point, no modification should be put in place
* Prod is restricted to *fully functioning* code
* Available to run on any platform: Local machine, HPC cluster, Cloud Cluster
