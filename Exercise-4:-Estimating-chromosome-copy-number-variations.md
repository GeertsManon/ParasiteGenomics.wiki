Based on read depths, we will estimate [copy number variations](https://www.genome.gov/genetics-glossary/Copy-Number-Variation). We will start by computing the read depth at each position within the genome using [SAMtools depth](http://www.htslib.org/doc/samtools-depth.html). Note that you could count only the reads with a minimum mapping quality Q. It is important to leave this option at the default value of 0. This is because reads will have a low mapping quality within gene arrays (or genes with high copies). After all, such reads potentially map to multiple positions. We will use the `-a` option to output depths at all positions, including those with zero reads.
```
samtools depth -a LC2434A1_sorted.bam > LC2434A1_sorted.depth
```

Repeat this step for isolate PER069A1 and LC1408A1.
```
samtools depth -a LC1408A1_sorted.bam > LC1408A1_sorted.depth
samtools depth -a PER069A1_sorted.bam > PER069A1_sorted.depth
```

Have a look at the depth file. Notice that the first column contains the chromosome identifier, the second column the position in the chromosome and the third column contains the read depth. Per position in the reference genome, the read depth is thus given (i.e. [per site read depth or coverage](https://www.nature.com/articles/nrg3642)).
```
less -S LC2434A1_sorted.depth
```

We will now analyze the read depth in R to estimate chromosome and local copy numbers. Download following files from the supercomputer to your local computer:
* Step one: 

