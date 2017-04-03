# Homework Task for Spring Break 2017
## General Information
* Due Date: 21/24. April 2017
* Deliverables:
  * Written report (max. 2 pages, see details below), please send it not later than 21.04.2017. 
  * Oral presentation of work (5-10 min.; slides are allowed, but not required)
* Work in groups of two is allowed. The groups should be reported by email to Prof. Glöckner no later than 04. April 2017.
* The work on this task counts towards your course grade.

## Task Description
Your starting materials are the sequencing data for shotgun metagenome and the 16S rDNA amplicon library for a sample from the [Ocean Sampling Day](http://oceansamplingday.org). You can find the data:
* On the server under: `/opt/ngs-course/spring_break_task_data/`
* For download here: https://owncloud.mpi-bremen.de/index.php/s/GJNZON6o3mrtodW

1. Compare the microbial taxonomic makeup of the sample based on the metagenome and the 16S rDNA amplicon data
   1. Pre-process the metagenomic data with the tools you already know (quality control, adaptor clipping, read merging)
   1. Extract the rDNA reads from the pre-processed metagenome data
   1. Run taxonomic analysis of the rDNA reads you extracted from the metagenome and the 16S rDNA amplicon data and compare the results. **TIP:** Upload the 16S rDNA reads you extracted from the metagenomic data, and the 16S amplicon data in the same SILVAngs project - make sure to name your files in a way that you can distinguish which one is which (SILVAngs uses the file name as the sample name).
1. Write a short (max. 2 pages!) summary of your work in the style of a journal publication, i.e. the following three sections should be present: Background, Materials & Methods, Results & Discussion.
   * The Background should cover the "Why am I interested in that sample?" 
   * The Materials & Methods should make sure anyone can reproduce your experiment.
   * The Results & Discussion should be focused on the resulting differences you see in the taxonomic makeup of the metagenome and amplicon data which were derived from **the same sample**, by using **different (metagenomic and amplicon based) approaches**. You should also attempt at least a basic ecological interpretation/discussion.
The report needs to be send not later than 21.04.2017 to all teachers.
1. Be prepared to show and discuss your work in less than 10 min. on 24. April 2017. We will also discuss issues you ran into, how you could continue your analyses, etc.
***
### Extra Credit Work
You can attempt to solve any of the following in addition to the mandatory work described above. Your efforts on these (even if incomplete or unsuccessful) will count towards the evaluation of the whole task, but only positively (you get extra credit for trying).
1. Determine the most abundant group of organisms in the sample (choose either dataset or a consensus if you can make one), download the genome of an organism from that most abundant group and map the metagenomic reads to it.
1. Find a function (gene) which is relatively ubiquitous in the marine environment and has a PFAM model available, and scan the metagenome data for it.
1. Implement any of the steps from the mandatory part by writing an own Dockerfile, create an own image, and run it using Docker.
***
### Tools repository ###
In case you were not able to install and run the tools by your own. All tools can also be found on the server at:
/opt/ngs-course/tools 