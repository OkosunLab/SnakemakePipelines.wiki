# Sample sheets

We have tried hard coding information into the snakefile itself (e.g. take all files in FASTQ_Raw/ and then work out which is read 1 which is read 2 and align everything) but this becomes difficult with a sufficiently complex pipeline.

Therefore we have implemented the use sample sheets that the pipeline will read and generate a python dictionary from allowing for multiple different things to be linked to a single sampleID.

## How to create a sample sheet

These sample sheets need to be in tsv format with the first line of the file being the headers expected by the pipeline

At the most basic a sample sheet needs to have the sample IDs as the first column under a header called sample i.e. 

sample |
--- |
sampleA |