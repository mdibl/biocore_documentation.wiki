## Introduction
These are the meta-principles by which all following Biocore projects/documentation should abide by.
In an effort to reduce redundancy, clutter, and general confusion, we have decided to transition to Github as a centralized source for documentation, project management, issue tracking, and task modularization.  This document serves as a how-to in helping describe what things go where, what is expected of the author(s), and general best practices.  To begin, lets lay out the components of a Github repository that we (currently) use.

## Code
First off, Code.  This section is the meat-and-potatoes of our repo(s), and holds all physical code related to said repo.  Moving forward, the following are to be included with the code in any repository:
* #### License:
We have not yet decided on the specific License to adhere to, probably GPL2, but one should exist nontheless.
* #### Readme.txt:
While repository specific details should exist in the Wiki, there should also be a ReadMe file that contains instructions on how to use the code, any dependencies that may be required, and a short blurb as to what it is / use cases.
* #### Docker File:
This won't be required for everything, but any program or cwl script we write / work with *should* have a Docker File associated with it.  This will greatly increase it's portability, help users avoid dependency hell, and improve stability. 