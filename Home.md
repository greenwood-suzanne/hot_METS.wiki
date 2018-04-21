******Welcome to the hot_METS wiki!******


Group Members: Suzanne Greenwood, Nathaniel Polley, and Christina Printzis

For our COMP 383 final project, we are working on the METS Microbiome Pipeline. This pipeline streamlines microbiome analysis by automating nearly the entire process from ascertaining raw sequence quality to the rendering of comparison plots of the two input groups. The user is expected to run the program in 3 parts either in RStudio or the command line. Part 1 asks the user to  provide a working directory containing FASTQ files corresponding to paired-end sequencing reads. This part then output quality profiles for the forward and reverse reads separately for the user to decide on filtering parameters. Part 2 then asks the user to input those parameters for the actual filtering of the reads. Part 2 outputs the quality profiles after filtering to ensure the user's satisfaction before entering the lengthiest portion of the analysis. Part 3 of the pipeline continues to extract just the unique sequences, merge paired-end reads and assign taxonomy by aligning to the Silva v132 database which must be included in the working directory. The taxonomy assignment portion is then followed by the production of alpha diversity, family-level and species-level comparison plots. These plots are the final output of the pipeline.  


Visit the other pages within this wiki to learn more about what the METS project is, our progress, plans, and code. 
