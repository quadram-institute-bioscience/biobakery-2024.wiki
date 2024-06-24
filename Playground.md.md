Some datasets:

ID | Taxonomy
---|--------------
GCF_000006945.2 | [_Salmonella enterica_ subsp. enterica serovar Typhimurium str. LT2](https://www.ncbi.nlm.nih.gov/datasets/taxonomy/99287)
GCF_009831375.1 | [_Mediterraneibacter gnavus_ ATCC 29149](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009831375.1/)
GCF_020526745.2 | [_Escherichia coli_ g83](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_020526745.2/)
GCF_900476435.1 | [_Shewanella benthica_](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_900476435.1/)
NC_012920_1_HsMT | _Homo sapiens_ (Mitoch) 
NC_020014_1_NcCHL | _Nannochloropsis gaditana_ (Chloroplast)


## Chopping reads

Using [seqfu shred](https://telatin.github.io/seqfu2/utilities/fu-shred.html?highlight=shred) we can chop a sequence in fragments,
in a systematic and ordered manner:

```bash
fu-shred -l 100 -s 5 -o PREFIX INPUT_FASTA.fa
```

## Files

In the NBI cluster, you can find genomes, reads and kraken2, metaphlan4, humann3 profiling:

```text
/qib/platforms/Informatics/outgoing/workshops/biobakery/playground/
```

This directory contains:

- data: input FASTA files (genomes)
- simulation: systematic fragments (FASTQ)
- kraken2: profiling of both reads and genomes using the "Standard" database
- bracken: recalibrated Kraken
- metaphlan4
- humann_3.7

