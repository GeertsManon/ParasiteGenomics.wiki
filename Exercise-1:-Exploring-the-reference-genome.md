Create an [index file](http://www.htslib.org/doc/faidx.html) for the reference genome using [samtools](http://www.htslib.org/doc/samtools.html).
```
samtools faidx LeishmaniaReference.fa
```
The index file allows `samtools` to quickly know the content (i.e. set of chromosomes) of the reference genome without reading the entire file. The output file (`.fai`) will contain different columns:
* Column 1: Chromosome name (e.g., LbrM_01_v4_35)
* Column 2: Length in bases (e.g., 277917 for chromosome 1)
* Column 3: Byte index where sequence begins (e.g., 15 for chromosome 1)
* Column 4: Bases per line (60 for all chromosomes)
* Column 5: Bytes per line (61 for all chromosomes)
```
LbrM_01_v4_35   277917  15      60      61
LbrM_02_v4_37   427050  282579  60      61
LbrM_05_v4_38   474095  716762  60      61
LbrM_10_v4_47   649053  1198774 60      61
```

❓**Question 1.1**: How many chromosomes are present in this reference genome?