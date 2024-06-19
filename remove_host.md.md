
[Hostile](https://github.com/bede/hostile) is a complete toolkit to remove human reads from a contaminated dataset.


## Install hostile

If you use a workstation or a VM, the easiest way would be to use BioConda:

```bash
# Create the hostile environment (once)
conda create -y -n hostile -c bioconda hostile

# Activate the environment (when needed)
conda activate hostile
```

## Download the reference database

The "telomere to telomere" release of the Human Genome will allow us to map most reads. Hostile allows us to download one or more [indexes](https://github.com/bede/hostile?tab=readme-ov-file#indexes).

To list the available indexes you can run `hostile fetch --list`, we will use in this tutorial a masked version:

```bash
hostile fetch --name human-t2t-hla.argos-bacteria-985_rs-viral-202401_ml-phage-202401
```

💡 This step is required only once

## Clean one sample

The syntax is straightforward. Here for clarity, we split the single command across multiple lines!

```bash
hostile clean \
  --fastq1 reads/ERR2619707_1.fastq.gz  --fastq2 reads/ERR2619707_2.fastq.gz 
  --threads 8 --out-dir reads/ \
  --index human-t2t-hla.argos-bacteria-985_rs-viral-202401_ml-phage-202401 > $BASE.json;
```

The output file is a report in JSON format:

```json
[
    {
        "version": "1.1.0",
        "aligner": "bowtie2",
        "index": "human-t2t-hla.argos-bacteria-985_rs-viral-202401_ml-phage-202401",
        "options": [],
        "fastq1_in_name": "ERR2619722_1.fastq.gz",
        "fastq1_in_path": "/biobackery-training/lokmer_2019_cameroon/raw_reads/ERR2619722_1.fastq.gz",
        "fastq1_out_name": "ERR2619722_1.clean_1.fastq.gz",
        "fastq1_out_path": "reads/ERR2619722_1.clean_1.fastq.gz",
        "reads_in": 35549326,
        "reads_out": 35529516,
        "reads_removed": 19810,
        "reads_removed_proportion": 0.00056,
        "fastq2_in_name": "ERR2619722_2.fastq.gz",
        "fastq2_in_path": "/biobackery-training/lokmer_2019_cameroon/raw_reads/ERR2619722_2.fastq.gz",
        "fastq2_out_name": "ERR2619722_2.clean_2.fastq.gz",
        "fastq2_out_path": "reads/ERR2619722_2.clean_2.fastq.gz"
    }
]
```
while in the output directory, you will find the cleed reads like:

* ERR2619722_1.clean_1.fastq.gz
* ERR2619722_2.clean_2.fastq.gz

## Clean multiple samples

Using a bash loop we can clean a whole directory. Here we assume the reads are divided in "_1" and "_2" (adjusting the script with _R1 and _R2 might be necessary)

```bash
INDEX=human-t2t-hla.argos-bacteria-985_rs-viral-202401_ml-phage-202401

for FWD in raw_reads/*_1.fastq.gz;
do   
   # Infer reverse filename
   REV=${FWD/_1/_2};   
   # Infer sample name (cutting the filename on the "_")
   BASE=$(basename $FWD | cut -f 1 -d _)
   # Run hostile
   hostile clean --fastq1 $FWD --fastq2 $REV --threads 8 --index $INDEX --out-dir reads/ > $BASE.json;
done
```

## Parse logs

We provide a script to generate a table starting from a set of JSON files:

```text
            Reads_Raw  Reads_Clean  Percentage_Human
SampleName                                          
ERR2619719   51811368     15639538            69.814
ERR2619713   31917936     30833446             3.398
ERR2619723   38631548     38072438             1.447
ERR2619714   36155970     35780878             1.037
ERR2619725   68206550     67505544             1.028
ERR2619711   41694746     41560574             0.322
ERR2619724   43416774     43294370             0.282
ERR2619710   45612618     45508400             0.228
ERR2619708   66957004     66812382             0.216
ERR2619726   55128218     55032948             0.173
ERR2619720   53021284     52930760             0.171
ERR2619721   49610646     49552522             0.117
ERR2619707   49129190     49075260             0.110
ERR2619709   63561106     63500966             0.095
ERR2619718   57795456     57746592             0.085
ERR2619715   45484602     45452422             0.071
ERR2619722   35549326     35529516             0.056
ERR2619717   61883014     61863692             0.031
ERR2619716   47240462     47225610             0.031
ERR2619712   41783018     41774148             0.021
```