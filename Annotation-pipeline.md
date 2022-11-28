![image](https://user-images.githubusercontent.com/22986506/204321564-34f6fcdc-ab35-4991-8032-d4da41c45f05.png)

## Genome preparation

### Contig renaming

Many programs are disproportionately slowed down contig names that are complex or contain special characters.

[`Cleanup_seq_names.txt`](https://github.com/joannarifkin/Hesperis_Hub/blob/main/Annotation/Cleanup_seq_names.txt) contains instructions to simplify sequence names.

### Contig cropping

Many programs are disproportionately slowed down by large numbers of contigs / genome fragments. Most small fragments are difficult to assemble and likely contain mostly repetitive sequence anyway. The original assembly contained contig lengths. 

[`toss_small_contigs.txt`](https://github.com/joannarifkin/Hesperis_Hub/blob/main/Annotation/toss_small_contigs.txt) contains instructions to remove all contigs under index 46 (i.e. under 1MB). 


### Indexing
