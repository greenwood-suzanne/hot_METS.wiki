# Software Requirements:

This pipeline can be run either as an Rscript through command line. The required packages: [dada2](https://benjjneb.github.io/dada2/dada-installation.html), [phyloseq](https://joey711.github.io/phyloseq/install.html), [ggplot2](http://ggplot2.org)
 

# To Import from GitHub:

In addition to the sample data, you will need the Pipeline folder containing the 3 R scripts that make up the pipeline.  

Import this file from GitHub using:

`git clone https://github.com/greenwood-suzanne/hot_METS.git`

`git fork https://github.com/greenwood-suzanne/hot_METS.git`


# Implementation:

The pipeline will take in this directory for input and runs through the following major steps:

-Filter and trim the raw data: Remove PCR/Sequencing primers, exclude all N bases, exclude all reads with low PHRED scores.

-Evaluate errors: this is a step neessary for getting taxonomy information later on. outputs plots of error x quality. (May take a few minutes)

-Pull out just the unique sequences: Remove duplicates from our filtered data set

-Merge the paired reads: Here we combine the forward and reverse reads so that we can ascertain taxonomy information in subsequent steps

-Remove chimeras: We want to have only properly matched forward and reverse reads

-Plotting with phyloseq: This portion is still being developed. It will output bar graphs of the taxonomic groups present in our two sample groups: Ghana and US for comparison.

In order to run the pipeline through the command line the correct arguments must be passed using the appropriate flags.
Part 2 must come before part 3, but part 1 is optional if the user already knows their desired filtering parameters. 

ex: `Rscript part1.R -f <your_directory_here>`

ex: `Rscript part2and3.R -f <your_directory> -F <forward_filter_length> -R <reverse_filter_length>  -T a<#nucls_to_trim_from_left>`

OR, if running MiSeq_SOP data:

ex: `Rscript part2_miseq.R -f <your_directory> -F <forward_filter_length> -R <reverse_filter_length>  -T a<#nucls_to_trim_from_left>`



# Results:

Tables proceed throughout the running of the pipeline:
	* out: out is a table that summarizes the number of reads in each file before and after filtering by PHRED score, 
* 	removing Ns and removing primers.
* 	seqtab: probably not useful to look at for this activity; lists occurances of reads in each file
* 	seqtab.nochim: same as seqtab but with chimeras removed. 
* 	track: track is a table that shows you how many reads are in each file after each step of the pipeline. 
* 	Recall that each of the steps that make up the columns of the table are removing "bad" reads whether they be
* 	full of N bases, duplicates, or contain chimeras.
* 	taxa: preliminary taxonomy table. Will likely take several minutes to run.
* 	taxa.print: taxonomy table adjusted for display. This contains all the taxonomy information we are able to obtain
* 	from checking against the silva version 132 database.

out is outputted to the Output folder as a tab-delimited file called filteredandtrimmed.txt.
taxa is outputted as a tab-delimited file called taxonomy.txt in the Output folder.
		
PNG Files:

* filtFqual.png: qualilty plot of forward reads after filtering
* 	filtRqual.png: qualilty plot of reverse reads after filtering
* 	fqual.png: qualilty plot of forward reads before filtering
* 	Rqual.png: qualilty plot of reverse reads before filtering
* familybarplot.png: comparison plot of family-level taxonomy
 

You will notice a new subdirectory "filtered" within your working directory. This contains the filtered files. All of your raw data files are unchanged; all filtering/denoising/dereplicating, etc. was done within the filtered subdirectory. The .txt and .png files above will be found in a subdirectory called Output.