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

This time I have been working on trimming of the bad quality reads. Since we were not sure about when it was actually necessary to trim, we have contacted Siddharth attaching the "Per base sequence quality" graphs of those read files whose last bases had a bad quality. Once he agreed that it would be nice to trim some regions, I did this on Galaxy taking into account that in most cases both R1 and R2 reads of paired-end sequencing are required to be uniform (so they were trimmed the same length). It was just necessary to upload the files to this platform and select the regions that I was interested in trimming. The only problem with this is the time it takes both uploading the files and downloading the trimmed ones. 

Once we have all the read files with a good quality, it is possible to proceed with HISAT2. This is a very fast and sensitive tool that we used in order to align these reads to a reference genome. We did this online on the Galaxy webpage and eventually got the read files aligned to the reference mouse genome.

**Thursday 6 December 2018**

We have met to explain to each other the achievements we have made and how we have done it. Then, we have also put everything together and work on the presentation for Seminar 2 that we have tomorrow. We have split the parts according to what we have been working on and practiced it several times to make sure we do not overlap.

**Friday 14 December 2018**

We have attended Seminar 3 and we have gotten some hints about how a good poster should look. Also, we saw some bad examples of posters, so that we know what kind of mistakes, structures or details we should avoid when making the poster for our project. After this class, our group has been discussing how we should split the work for the Christmas break and when we should be done with the poster. 

There are three steps left: perform the read counting with HTSeq, which will allow us to know how many of the reads are mapping to each gene, which directly relates with the expression of that gene; then, we want to perform differential expression analysis with DESeq2, so that we are able to see what genes are being differentially expressed between embryonic and postnatal liver mice stages; and finally, since we believe that looking at gene sets tells us much more relevant biological information than looking at the individual genes, we would also like to perform gene set enrichment analysis with the aid of piano package. This way, we will see what pathways are being down- or up-regulated between these two stages and it will be easier to draw biological conclusions from this.

**Christmas break**

During this break we have continued working on the project. First, we focused on finished all the steps that were left, which included differential expression analysis with DESeq2 and Gene Set Enrichment using the piano package.

Once these two last three steps were performed, we started working on the poster. We wanted to make it clear, with not too much text and visually attractive. Thus, we made a background, a workflow section and then presented the two main results we had gotten from this project: a volcano plot showing the differentially expressed genes between embryo and postnatal mice liver samples, and the gene set enrichment analysis boxplot. Finally, we wrapped up by presenting the main conclusions from this project and what can be done in the future to further understand why this differential expression of certain genes is taking place.

**Monday 14 January 2019**

Today we have had the poster session, where we had the opportunity to see other groups' posters, listen to their explanations on the projects and ask all the questions we had. It was very useful to have people come and look at our poster, listen to what we did and debate some interesting questions that arise in this kind of situations. It is good to have the perspective from people who have not been involved in this project, since new questions we did not think about before may arise and make us think through the project from another perspective. Overall, I think everyone did a great job, the posters looked quite nice and everyone was very confident when explaining what they had being doing.

**Future directions**

After obtaining the differentially expressed genes and gene sets, it seems interesting to pay attention to why these specific genes are being changed and draw biological interpretations from such results. It could be interesting to use more time points for further studies, since here we were only required to compare E15.5 and P29 stages, but there were more data available for time points in between these two stages. This analysis would show how this shift happens, and we could understand the whole process rather than just observing a sharp shift between two quite separated stages. It could even be interesting to analyze the RNA-seq reads that were also available for brain samples and try to understand how this organ develops from the embryonic until the adult stage. Also, since one of the main problems we had was on the performance of the HTSeq tool, we could look for other implemented tools that are more user-friendly and can give us some results. And finally, since we are analyzing liver samples, it would also make sense to continue with metabolic modelling, so that we can really understand the processes in which the differentially expressed genes are involved and draw some interesting biological conclusions from this.