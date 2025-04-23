In this exercise, you'll identify local copy number variations through sliding window analysis of read depths.

## 1️⃣ Sliding window analysis

Local copy number variations can be identified by analyzing read depths in windows across the genome. We'll compute the **median read depth within non-overlapping windows** of 10 [kb](https://www.genome.gov/genetics-glossary/Kilobase) (kilobases):

```
# Calculate local median depths for 10kb windows on chromosome 10
LC2434A1.chr10 <- calc_local(LC2434A1)
head(LC2434A1.chr10)
```
This produces a table where:
Column | Description
-- | --
Column 1 | Position of the 10kb window on chromosome 10
Column 2 | Median read depth for that window

## 2️⃣ Normalizing for chromosome copy number

To correct for chromosome-level CNVs, divide the 10kb median read depths by the median chromosomal read depth:
```
# Get median depth for chromosome 10
LC2434A1.chr10.median <- median(LC2434A1[which(LC2434A1$Chromosome=='LbrM_10_v4_47'),3])

# Calculate normalized read depth (haploid copy number) for each window
LC2434A1.chr10$HaploidCN <- LC2434A1.chr10$Depth/LC2434A1.chr10.median
head(LC2434A1.chr10)
```

## 3️⃣ Statistical detection of local CNVs

Theoretically, when there are no local copy number variations, the median haploid read depths for each 10kb window should be approximately 1.0. Regions where the median haploid read depth significantly deviates from 1.0 represent potential local copy number variations.
Calculate the [standard score](https://en.wikipedia.org/wiki/Standard_score) (Z-score) to identify statistically significant variations:

```
# Calculate Z-scores for the haploid copy numbers
LC2434A1.chr10$Zscore <- calc_z(LC2434A1.chr10$HaploidCN)

# Visualize the Z-score distribution
plot_z(LC2434A1.chr10)
```

The Z-score indicates how many standard deviations a value is from the mean. Values beyond ±2 are commonly considered significant.

❓Question 5.1: Which genomic windows show a Z-score larger than 2?

❓Question 5.2: Which genomic windows show a Z-score smaller than -2?

Repeat the analyses for isolate PER069A1 and LC1408A1.

## 4️⃣ Comparative Analysis Between Species

Specifically for this study, we are interested in whether there is a difference in genomic structure between the two _Leishmania_ species. Therefore, we want to compare the median read depths in isolate LC2434A1 (_L. peruviana_) with isolate PER094A1 (_L. braziliensis_). To do so, subtract their haploid copy numbers:
```
cnv <- LC2434A1.chr10$HaploidCN - PER069A1.chr10$HaploidCN
```
and plot the results:
```
plot(cnv, type = 'l', lwd = 2, ylab = 'scaled haploid read depth')
```
❓Question 5.3: What do you observe?

> 🎁 It's Friday afternoon, I'll answer this one for you so that we can all leave in peace and get a drink or two 🍻: the plot shows a significant drop between genomic positions 20 and 30. This indicates a substantial difference in copy number between the two isolates in this specific region of chromosome 10. The negative values suggest that PER069A1 (_L. braziliensis_) has higher copy numbers in this region compared to LC2434A1 (_L. peruviana_). This region might represent a species-specific structural variation that could contribute to phenotypic differences between _L. peruviana_ and _L. braziliensis_.

