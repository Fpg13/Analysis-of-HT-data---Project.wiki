**G7 - MOUSE ORGAN DEVELOPMENT PROJECT DIARY**

**Thursday 29 November 2018**

* PPT project overview
* Read relevant literature
* Contact Siddharth
* Prepare presentation seminar 1

In order to prepare for the first seminar, we have looked at the powerpoint presentation that is uploaded in our group files. It has given us a very good background idea of what the project is about and the steps that have been followed. It also shows interesting results about how RNA-seq levels vary in brain and liver between embryonic and postnatal stages.

We have also contacted the person responsible for this study. He has given us advice regarding what steps we should follow and what we should look at for this project. First of all, we have to perform the quality control (QC) of the RNA-seq reads and see how the data look after QC. For this we have already started to look at the RNA-seq FAST files and our next step will be to use the fastqc tool to analyze the quality of the sequenced reads.

**Friday 30 November 2018**

Seminar 1. We have introduced our project to the class. We have made a brief introduction of what the project is about, the goals we are supposed to achieve and the means to achieve such goals. The feedback we have obtained will be useful for the next seminars, to know what we should focus on for this project. 

**Monday 3 December 2018**

We have had a group meeting to discuss how to start working on the project and what goals we should achieve for the second seminar the end of this week. 

The first thing is to download the 8 files we have (4 E15.5 RNA-seq data files and 4 P29 RNA-seq data files). Since these files are too big, we have used Uppmax to download them using the *wget* tool. Then we have performed quality control of each file by using the *fastqc* tool that is already available in Uppmax; *multiqc* has also been used to gather all the quality control graphs into a single report. Next, we have to read some literature to determine which thresholds we should apply to improve the quality of the data (trimming, adapters removal...).

**Wednesday 5 December 2018**

This time I have been working on trimming of the bad quality reads. Since we were not sure about when to tream, we have contacted Siddharth 

![]( /home/fernando/Desktop/Screenshot from 2018-12-06 11-52-17.png)