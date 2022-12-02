![image](https://user-images.githubusercontent.com/22986506/204321564-34f6fcdc-ab35-4991-8032-d4da41c45f05.png)

## RNASeq samples

For our RNASeq data, we included 10 floral samples (5 purple and 5 white) and 10 leaf samples. All were collected from populations at the Koffler Scientific Reserve at Jokers Hill. 

## Genome preparation

### Contig renaming

Many programs are disproportionately slowed down contig names that are complex or contain special characters.

[`Cleanup_seq_names.txt`](https://github.com/joannarifkin/Hesperis_Hub/blob/main/Annotation/Cleanup_seq_names.txt) contains instructions to simplify sequence names.

### Contig cropping

Many programs are disproportionately slowed down by large numbers of contigs / genome fragments. Most small fragments are difficult to assemble and likely contain mostly repetitive sequence anyway. The original assembly contained contig lengths. 

[`toss_small_contigs.txt`](https://github.com/joannarifkin/Hesperis_Hub/blob/main/Annotation/toss_small_contigs.txt) contains instructions to remove all contigs under index 46 (i.e. under 1MB). 


### Indexing

[`STAR_index_11-16-2022.sh`](https://github.com/joannarifkin/Hesperis_Hub/blob/main/Transcriptome_assemblies/STAR_index_11-16-2022.sh) and [`STAR_index_big_contigs_11-28-2022.sh`](https://github.com/joannarifkin/Hesperis_Hub/blob/main/Transcriptome_assemblies/STAR_index_big_contigs_11-28-2022.sh) contain scripts to index the full and cropped genomes for RNASeq alignment.

## Transcriptome assembly

### Read normalization

We used Trinity's normalization pipeline to normalize reads from all samples, increasing computational efficiency by eliminating redundancy. [`Trinity_normalize_reads_array.sh`](https://github.com/joannarifkin/Hesperis_Hub/blob/main/Transcriptome_assemblies/Trinity_normalize_reads_array.sh) and the additional "leftovers" normalization array call an array job to run Trinity in "--just-normalize-reads" mode for each transcriptome sample. Normalized reads were used for all transcriptome assemblies, i.e. both the _de novo_ assemblies and as evidence for the BRAKER pipeline.

### Alignment

We performed genome-guided alignments with Trinity and used RNA evidence to support BRAKER's gene predictions. To align RNA sequences, we used [STAR](https://github.com/alexdobin/STAR) in 2-pass mode. 

We performed separate alignments for pre- and post-normalization reads, and to the "big_contigs" and untrimmed assembly. 

### Genome-guided assembly with Trinity

For the genome-guided Trinity assembly, we [merged alignment files](https://github.com/joannarifkin/Hesperis_Hub/blob/main/Transcriptome_assemblies/samtools_merge.txt) and [ran an assembly](https://github.com/joannarifkin/Hesperis_Hub/blob/main/Transcriptome_assemblies/Trinity_genome_guided_all_normalized_merged_bam.sh) with all normalized reads (~427 million total). 

### De novo assembly with Velvet

### De novo assembly with TransABySS

### De novo assembly with SPAdes

### Assembly filtering with Evidential Gene
