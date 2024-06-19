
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
        "fastq1_in_path": "/Volumes/Research-Groups/CoreBioInfo/projects/biobackery-training/lokmer_2019_cameroon/raw_reads/ERR2619722_1.fastq.gz",
        "fastq1_out_name": "ERR2619722_1.clean_1.fastq.gz",
        "fastq1_out_path": "reads/ERR2619722_1.clean_1.fastq.gz",
        "reads_in": 35549326,
        "reads_out": 35529516,
        "reads_removed": 19810,
        "reads_removed_proportion": 0.00056,
        "fastq2_in_name": "ERR2619722_2.fastq.gz",
        "fastq2_in_path": "/Volumes/Research-Groups/CoreBioInfo/projects/biobackery-training/lokmer_2019_cameroon/raw_reads/ERR2619722_2.fastq.gz",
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