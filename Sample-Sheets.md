# Sample sheets

## Contents

1. (How to create a sample sheet)[#how-to-create-a-sample-sheet]
2. (Writing pipelines involing sample sheets)[#writing-pipelines-involing-sample-sheets]
    1. (Generating the dictionary)[#Generating-the-dictionary]
    2. (Accessing bits of the dictionary)[#Accessing-bits-of-the-dictionary]

We have tried hard coding information into the snakefile itself (e.g. take all files in FASTQ_Raw/ and then work out which is read 1 which is read 2 and align everything) but this becomes difficult with a sufficiently complex pipeline.

Therefore we have implemented the use sample sheets that the pipeline will read and generate a python dictionary from allowing for multiple different things to be linked to a single sampleID.

## How to create a sample sheet

These sample sheets need to be in tsv format with the first line of the file being the headers expected by the pipeline

At the most basic a sample sheet needs to have the sample IDs as the first column under a header called sample i.e. 

sample |
--- |
sampleA |

This column is used to form the keys of the dictionary.

Other columns can be added as required by the pipeline. The below outlines the minimum Sample.Sheet require for the matched tumour normal variant calling pipeline e.g.

sample | tumour | tumourID | normal | normalID
--- | --- | --- | --- | ---
sampleA | Alignment/sampleA.bam | sampleA | Alignment/sampleA.normal.bam | sampleA.normal
sampleB | Alignment/sampleB.bam | sampleB | Alignment/sampleB.normal.bam | sampleB.normal

The first row is taken and used as the headers for sub dictionaries, leading to a nested dictionary structure like this:

```bash
{"sampleA": {
     "sample": "sampleA",
     "tumourBam": "Alignment/sampleA.bam",
     "tumourID": "sampleA",
     "normalBam": "Alignment/sampleA.normal.bam",
     "sample": "sampleA.normal"
    },
"sampleB": {
     "sample": "sampleB",
     "tumourBam": "Alignment/sampleB.bam",
     "tumourID": "sampleB",
     "normalBam": "Alignment/sampleB.normal.bam",
     "sample": "sampleB.normal"
    }
}
```

## Writing pipelines involing sample sheets

### Generating the dictionary

The following code will generate the nested sample dictionary:

```python
## Load Sample Sheet
sampleFile = open(config["SampleSheet"]).readlines()
## Take the first line as a header
header = sampleFile.pop(0).rstrip().split("\t")
## Generate sample dictionary
sampleSheet = {}
## Run through the sample file and create a dictionary
for line in sampleFile:
        ## Remove whitespace and split on tabs
        line = line.rstrip().split("\t")
        ## zip the line info (values) and the header (keys) to generate a dictionary
        rv = dict(zip(header, line))
        ## if the sample name isn't in the dictionary keys:
        if not rv["sample"] in sampleSheet.keys():
                ## Add it and attach the dictionary
                ## N.B. "sample" needs to be unique
                sampleSheet[rv["sample"]] = rv
        ## If there are multiple samples
        else:
                ## Raise and error and complain about it.
                raise Exception("Sorry, please make sure the sample column is unique")
```

You can pop this at the top of your snakefile to read in the sample sheet (the SampleSheet needs to be defined in the yaml file)

### Accessing bits of the dictionary

As it is a python dictionary you can access any part of this object like you would any other dictionary.

If your pipeline has a sample wildcard that matches the samples IDs in the first column you could access the tumour bam file like so:

```python
sampleFile["{sample}"]["tumour"]
```

importantly though in order to use wildcards like this, you will need to use the lambda functionality. e.g.

```python
rule foo:
    input:
         tumour=lambda w: sampleSheet[w.sample]["tumour"], 
         normal=lambda w: sampleSheet[w.sample]["normal"]
    params:
         normalfile=lambda w: "-normal-sample {}".format(sampleSheet[w.sample]["normalID"])
```

Here the call to lambda is storing the current wildcards into w and you can access them by using w.name. Above we use w.sample to get the sample wildcard.