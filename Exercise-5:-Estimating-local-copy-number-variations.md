Local copy number variations can be identified through sliding window analyses of median read depths. In this process, we will compute the **median read depth within non-overlapping windows** of 10 [kb](https://www.genome.gov/genetics-glossary/Kilobase). The following command will provide a table, where the first column displays the 10kb windows across chromosome 10, and the second column shows the corresponding median read depths.
```
LC2434A1.chr10 <- calc_local(LC2434A1)
head(LC2434A1.chr10)
```

To correct for variation in chromosome copy numbers, divide the 10 kb median read depths by the median chromosomal read depth:
```
LC2434A1.chr10.median <- median(LC2434A1[which(LC2434A1$Chromosome=='LbrM_10_v4_47'),3])
LC2434A1.chr10$HaploidCN <- LC2434A1.chr10$Depth/LC2434A1.chr10.median
head(LC2434A1.chr10)
```

Repeat these analyses for isolate PER069A1 and LC1408A1.

Remember, the median genome-wide read depth is different for each isolate. Theoretically, when there are no local copy number variations, the median haploid read depths for each 10 kb window should be approximately 1. Genomic regions where the median haploid read depth strongly deviates from 1 are putative regions of local copy number variations. One approach to statistically detect such local copy number variation is by calculating the [standard score](https://en.wikipedia.org/wiki/Standard_score) (Z-score), which gives an idea about the fractional number of standard deviations by which the value of a data point is above or under the mean observed value. Calculate the Z-score for the median haploid read depths in chromosome 10 for isolate LC2434A1 and visualize its distribution:
```
LC2434A1.chr10$Zscore <- calc_z(LC2434A1.chr10$HaploidCN)
plot_z(LC2434A1.chr10)
```

❓Question 5.1: Which genomic windows show a Z-score larger than 2?

❓Question 5.2: Which genomic windows show a Z-score smaller than -2?

Specifically for this study, we are interested in knowing whether there is a difference in genomic structure between the two Leishmania species and, if so, we want to identify it. Therefore, we want to compare the median read depths in isolate LC2434A1 (L. peruviana) with isolate PER094A1 (_L. braziliensis_). Subtract the haploid read depth of both:
```
cnv <- LC2434A1.chr10$HaploidCN - PER069A1.chr10$HaploidCN
```
and plot the results:
```
plot(cnv, type = 'l', lwd = 2, ylab = 'scaled haploid read depth')
```
❓Question 5.3: What do you observe?