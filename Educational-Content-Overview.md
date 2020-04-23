There are a few main sources of educational content that I have been looking to draw from, for the Bioinformatics Core’s teaching efforts going forward. Some I have already covered and are contained in my Intro to Bioinformatics Tools and Resources material. These include the training components provided by organizations such as Ensembl, Uniprot, and NCBI. EMBL-EBI also has a fantastic course in introductory bioinformatics, though, it focuses a bit more on the subjects listed above and not much on how to conduct, say, an RNA-seq analysis from start to finish. 

While this material is still valuable, I think that it will be best implemented as an augment to a more involved course. Alternatively, it could be a course of its own, a prereq before the actual bare-metal computational work begins. Speaking of computational work, I believe I have found a solid candidate to base our course(s) on. The Harvard Chan Bioinformatics Core (HBC) has very comprehensive Github repositories, containing tutorials on everything from the access of genomic data (covered above), to basic Unix shell proficiency, working on HPC clusters, RNA and SC seq analysis, and differential gene expression. In addition to the robust training material they offer, they also compiled a list of resources to draw from, much like I am attempting to do now.

In looking through this material, something to keep in mind is the age and relevance of such content. We don’t want to be pushing age old guides using Perl, as opposed to Python and/or R. Loosely, I believe a solid roadmap would look similar to the above, with an intro to the science of Bioinformatics, followed by how to access the data needed for analysis, bundled with basic Unix shell work. In lieu of an onsite HPC cluster, we will use AWS for our compute needs. I think that an introduction to working with an Amazon Cloud instance would flow nicely from the Unix shell material and would increase the confidence of our students in their CLI abilities. We would then follow with the hands-on Bioinformatics analysis portion, not just showing how to do the work, but why, and the importance of each step in the process.

In how to structure these courses, I think setting up a Github repository containing all required materials would be best. Additionally, instead of simply containing links to documentation for the various course components, we should have an actual workshop or lecture detailing how to use them in our context. Since there is a non-zero chance that we’ll be hosting these courses remotely, it may also be worth it to record pre- and post-lectures, if not entire ones, for reference. That way, though most of the instruction will be live, students will be able to work through some pre-lecture material (and ask follow-up questions live). The post-lecture content would include some answers to FAQs that may not have came up in the live class. The post-lectures could also lead into the next class, with some take-home questions for the students.

Depending on the timetable we have (and the depth in which these courses will explore) I think we should also touch on using git version control, and maybe containerization and the importance of data parity. This would help cement the Bioinformatics Core’s goal of generating and maintaining robust and reproducible workflows and analyses. While some of the extra content may be a bit overkill, I believe that we should at least introduce them to the concepts, and especially the importance of following (our) best practices.

An alternative to simply having a Github repo could be a MDIBL Bioinformatics Core Github site. Though fairly simple in structure, it may be worth it to have as a reference location. They're easy to make (the utility is built into Github), and can provide a bit more structure into where to go and what to do next, as opposed to just having a README as a guide.

## Links
*  Melbourne Bioinformatics Course
	* https://www.melbournebioinformatics.org.au/tutorials/guides/bioinfo/
* EMBL-EBI
	* https://www.ebi.ac.uk/training/online/course/bioinformatics-terrified/what-bioinformatics-0
        * https://www.ebi.ac.uk/training/online/course/guide-uniprot-students
* HBC Training Material
        * https://hbctraining.github.io/Intro-to-Shell/
	* https://github.com/hbctraining/bioinformatics_online
	* https://github.com/nathanielmki/bioinformatics_online/blob/master/lists/online_trainings.md
* AWS S3 Tutorial
	* https://aws.amazon.com/getting-started/hands-on/backup-files-to-amazon-s3/
	* https://aws.amazon.com/getting-started/hands-on/launch-a-virtual-machine/
* Galaxy RNA-seq Material
        * https://galaxyproject.org/tutorials/rb_rnaseq/
        * https://galaxyproject.github.io/training-material/topics/sequence-analysis/tutorials/quality-control/tutorial.html

