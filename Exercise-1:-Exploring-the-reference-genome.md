Create an [index file](http://www.htslib.org/doc/faidx.html) for the reference genome using [samtools](http://www.htslib.org/doc/samtools.html).
```
samtools faidx LeishmaniaReference.fa
```
The index file allows `samtools` to quickly know the content (i.e. set of chromosomes) of the reference genome without reading the entire file. The output file (`.fai`) will contain different columns:

Column | Description | Example
-- | -- | --
1 | The name of the reference sequence | LbrM_01_v4_35
2 | Total length of this reference sequence (in bases) | 277917
3 | The byte index where the contig sequence begins | 15
4 | Bases per line in the FASTA file | 60
5 | Bytes per line in the FASTA file | 61



```
LbrM_01_v4_35   277917  15      60      61
LbrM_02_v4_37   427050  282579  60      61
LbrM_05_v4_38   474095  716762  60      61
LbrM_10_v4_47   649053  1198774 60      61
```
Notice how the byte index in column 3 increases by roughly the amount in column 2, as each chromosome's data follows the previous one in the file.

❓**Question 1.1**: How many chromosomes are present in this reference genome?