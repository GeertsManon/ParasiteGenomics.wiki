In this exercise, you'll examine the raw sequencing data in FASTQ format, understanding its structure and content.

Use the following command to view one of the [FASTQ files](https://knowledge.illumina.com/software/general/software-general-reference_material-list/000002211). The `-S` option is used to chop long lines rather than wrapping. To quit the viewing page, type `q`.
```
less -S LC2434A1.1.fq
```

There are always four lines per read. The first line starts with `@`, followed by the label. The second line represents the sequence itself. The third line starts with `+`. Sometimes, the `+` line contains a second copy of the label. The fourth line contains the [Q scores represented as ASCII characters](https://www.drive5.com/usearch/manual/quality_score.html).

```
@HX6_25028:1:2207:5223:43167/1
CCTGCGACACCCTCTCCCACTGTACCGGGGAAATCCTCCCGAGGGCCAGGGTACACGGGTTAGGGTTAGGGTTAGGGTACACGGGTTAGGGTTAGGGTTAGGGTTAGGGTTAGGGTTAGGGTTAGGGTTAGGGTTAGGGTTAGGGTAGATC
+
<<AAFJAJJFA<FF<FAJFJJ<JF<JJJJJA<JA<<A<JJF7F<FJJA<FJJF<<<FJJ<-<AFJ<<A<FJ7FJFFF<J<JJJFJJ-7AJJA-7AJF7-<<FA7-FAJJ--77FA-7AFFF-7-AFFJ--7FF<--AAF7--AAJJA<<7F
```
❓**Question 2.1**: How many FASTQ files are there for isolate LC2434A1?

❓**Question 2.2**: Why are there more than one FASTQ file?

❓**Question 2.3**: What is the total number of reads for isolate LC2434A1?


> 💡 Hint: with `grep`, you can use `^` to force a pattern to match only at the start. The following example displays lines starting with the `@` only: `grep '^@' <file.fq>`. Please take a look at the documentation of [grep](https://www.ibm.com/docs/en/aix/7.1?topic=g-grep-command#grep__row-d3e143928) to find the **correct parameter** for counting matching lines. 


