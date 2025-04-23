# 1️⃣ Index reference genome

[BWA](https://bio-bwa.sourceforge.net/bwa.shtml) is a software package for mapping reads against a large reference genome. First, build an index for the _Leishmania braziliensis_ reference genome:

```
bwa index LeishmaniaReference.fa
```

# 2️⃣ Map reads to reference genome

Map the reads of the LC2434A1 isolate using `bwa mem`. We specify the option `-M` (mark shorter split hits as secondary) to avoid BWA producing multiple primary alignments for different parts of the query sequence (this is only useful when dealing with long reads). According to the alignment tool's algorithm and criteria, **primary alignments** are the best alignment(s) for a given read to the reference genome. These alignments are typically used for downstream analyses, such as variant calling, and are usually reported in the output file of the alignment tool. In other words, primary alignments are the most likely match between the read and the reference genome and are usually of the highest quality. 

On the other hand, **secondary alignments** are additional alignments for a given read that are still considered plausible matches to the reference genome but are not as good as the primary alignment. These alignments are often produced when the read can be mapped to multiple locations in the reference genome or contains a highly repetitive sequence. Secondary alignments are typically less reliable than primary alignments and are not used as frequently in downstream analyses.
```
bwa mem -M LeishmaniaReference.fa LC2434A1.1.fq LC2434A1.2.fq > LC2434A1.sam
head LC2434A1.sam
```

Convert the [SAM file](https://wiki.bits.vib.be/index.php/SAM/BAM) to a BAM file with `samtools view`. The `-b` option outputs the input file in BAM format, the `-o` option is the name of the output file in BAM format:
```
samtools view -b -o LC2434A1.bam LC2434A1.sam
```

# 3️⃣ Sort mapped reads
Sort the BAM file (otherwise, the indexing, subsequently required for downstream tools, won't work):
```
samtools sort -o LC2434A1_sorted.bam LC2434A1.bam
```

Index the BAM file so that it can be read efficiently by programs (e.g. IGV):
```
samtools index LC2434A1_sorted.bam
```

A [BAM file](https://wiki.bits.vib.be/index.php/SAM/BAM) (.bam) is the compressed binary version of a SAM file that is used to represent aligned sequences. The alignments section includes the read name, read sequence, read quality, alignment information, and custom tags. The read name includes the chromosome, start coordinate, alignment quality, and the match descriptor string. Have a look at the content of the BAM file:
```
samtools view LC2434A1_sorted.bam | less -S
```

# 4️⃣ Calculate mapping statistics
[SAMtools view](http://www.htslib.org/doc/samtools-view.html) provides many options to manipulate the alignment file. For instance, count the number of records in your BAM file:
```
samtools view -c LC2434A1_sorted.bam
```

If we're only interested in counting the total number of mapped reads, we can add the `-F` (have none of the FLAGs present) `4` [flag](https://broadinstitute.github.io/picard/explain-flags.html). Alternatively, we can count only the unmapped reads with `-f` (have all of the FLAGs present) `4`. The `-f/-F` options to the `samtools` command allow us to query based on the presence/absence of bits in the FLAG field of the BAM file. So, `-f 4` only outputs alignments that are unmapped (flag 0x4 is set) and `-F 4` only outputs alignments that are not unmapped (i.e., flag 0x4 is not set), and that are thus mapped.
```
samtools view -c -F 4 LC2434A1_sorted.bam
```

Another useful tool is [SAMtools flagstat](http://www.htslib.org/doc/samtools-flagstat.html) that will print out the alignment statistics:
```
samtools flagstat LC2434A1_sorted.bam
```

❓Question 3.1: How many alignments are there in total in your alignment file?

❓Question 3.2: Is this the same number as the one obtained for question 2.3? Why (not)?

❓Question 3.3: What is the percentage of alignments that are mapped in proper pair?

❓Question 3.4: How many alignments with mapping quality higher than 20?

> 💡 Hint: have a look at the [samtools view documentation](http://www.htslib.org/doc/samtools-view.html) and the `-q` option.