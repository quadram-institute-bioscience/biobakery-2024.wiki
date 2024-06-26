## How to run on HPC (offline mode)

### Metaphlan4
1. **Required inputs:**
- **Reads-file** (single-end or paired-end)
> Note: Metaphlan does not use paired-end information​. As a result, the best way to use paired-end sequencing data with Metaphlan4 is to concatenate forward and reverse reads into a single FASTA or FASTQ file.

- **Database**:
`METAPHLAN_BOWTIE2_DB=/qib/platforms/Informatics/databases/metaphlan4/`

2. **Load metaphlan4**
```sh
source package metaphlan__4.1.1
```
3. **For help**
```sh
metaphlan --help
usage: metaphlan --input_type {fastq,fasta,bowtie2out,sam} [--force] [--bowtie2db METAPHLAN_BOWTIE2_DB] [-x INDEX]
                 [--bt2_ps BowTie2 presets] [--bowtie2_exe BOWTIE2_EXE] [--bowtie2_build BOWTIE2_BUILD]
                 [--bowtie2out FILE_NAME] [--min_mapq_val MIN_MAPQ_VAL] [--no_map] [--tmp_dir] [--tax_lev TAXONOMIC_LEVEL]
                 [--min_cu_len] [--min_alignment_len] [--add_viruses] [--ignore_eukaryotes] [--ignore_bacteria]
                 [--ignore_archaea] [--ignore_ksgbs] [--ignore_usgbs] [--stat_q] [--perc_nonzero]
                 [--ignore_markers IGNORE_MARKERS] [--avoid_disqm] [--stat] [-t ANALYSIS TYPE] [--nreads NUMBER_OF_READS]
                 [--pres_th PRESENCE_THRESHOLD] [--clade] [--min_ab] [--profile_vsc] [--vsc_out VSC_OUT]
                 [--vsc_breadth VSC_BREADTH] [-o output file] [--sample_id_key name] [--use_group_representative]
                 [--sample_id value] [-s sam_output_file] [--legacy-output] [--CAMI_format_output]
                 [--unclassified_estimation] [--mpa3] [--biom biom_output] [--mdelim mdelim] [--nproc N]
                 [--subsampling SUBSAMPLING] [--subsampling_output SUBSAMPLING_OUTPUT]
                 [--subsampling_paired SUBSAMPLING_PAIRED] [-1 FORWARD_READS] [-2 REVERSE_READS] [--mapping_subsampling]
                 [--subsampling_seed SUBSAMPLING_SEED] [--install] [--offline] [--force_download]
                 [--read_min_len READ_MIN_LEN] [-v] [-h]
                 [INPUT_FILE] [OUTPUT_FILE]
```

4.  **Run metaphlan**
```
metaphlan reads.fastq \​
    --input_type fastq \​
    -o reads-50k_profile.txt \​
    --bowtie2db /qib/platforms/Informatics/databases/metaphlan4/ \​
    --offline \​
    --unclassified_estimation -t rel_ab
```
> `reads.fastq`: input file
`--input_type`: input file-type {fastq,fasta,bowtie2out,sam}  
`-o`: output file  
`--bowtie2db`: Metaphlan database  
`--offline`: to run offline, MetaPhlAn will not check for new database updates.  
`--unclassified_estimation`: To get unclassified reads  
`-t`: Type of analysis to perform (`rel_ab`: profiling a metagenome in terms of relative abundances)

For further help: [Biobakery: Metaphlan-4](https://github.com/biobakery/MetaPhlAn/wiki/MetaPhlAn-4)


