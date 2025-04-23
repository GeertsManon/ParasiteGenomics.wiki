In this exercise, you'll analyze read depth data to identify chromosomal copy number variations between different isolates.

# 1️⃣ Calculate per-site read depths (supercomputer)

We will estimate [copy number variations](https://www.genome.gov/genetics-glossary/Copy-Number-Variation) based on read depths. First, compute the read depth at each position within the genome using [SAMtools depth](http://www.htslib.org/doc/samtools-depth.html). We will use the `-a` option to output depths at all positions, including those with zero reads:

```
samtools depth -a LC2434A1_sorted.bam > LC2434A1_sorted.depth
```


Repeat this step for isolate PER069A1 and LC1408A1:
```
samtools depth -a LC1408A1_sorted.bam > LC1408A1_sorted.depth
samtools depth -a PER069A1_sorted.bam > PER069A1_sorted.depth
```

Examine the depth file format:
```
less -S LC2434A1_sorted.depth
```
Column | Description
-- | --
Column 1 | Chromosome identifier
Column 2 | Position in the chromosome
Column 3 | Read depth at that position

Note that the first column contains the chromosome identifier, the second column the position in the chromosome and the third column contains the read depth. Per position in the reference genome, the read depth is thus given (i.e. [per site read depth or coverage](https://www.nature.com/articles/nrg3642)).

# 2️⃣ Visual exploration of read depth files (R Studio) 

We will now analyze the read depths in R to estimate chromosome and local copy numbers. Download the following files from the supercomputer to your local computer:
* Step one: 
<img width="1467" alt="image" src="https://github.com/user-attachments/assets/3ce3bfa2-5643-479f-a127-586b75b7b671" />

* Step two: 
<img width="1513" alt="image" src="https://github.com/user-attachments/assets/46815f30-1c73-4f1e-821e-5a6310cf141a" />

* Step three: 
<img width="1513" alt="image" src="https://github.com/user-attachments/assets/1cf4e426-569c-4355-9005-fe73642eacd9" />


Within R Studio, set the working directory to the directory where you downloaded the files, e.g.:
```
setwd("~/Desktop/")
```

Install the R packages for this session:
```
if (!requireNamespace("ggplot2", quietly = TRUE))
  install.packages("ggplot2")
if (!requireNamespace("dplyr", quietly = TRUE))
  install.packages("dplyr")
if (!requireNamespace("plotly", quietly = TRUE))
  install.packages("plotly")
if (!requireNamespace("scales", quietly = TRUE))
  install.packages("scales")
```

Load the R packages:
```
library(plotly)
library(ggplot2)
library(dplyr)
library(scales)
```

I have written some functions that can be loaded into your R session. The functions in this script are designed to process and visualize genomic data regarding read depth, making it easier to identify variations in coverage that may indicate structural genomic variations:
```
source('Rscripts.R')
```
🤓 For the students who are interested in the code, simply type in your console:
```
View(read_depth)
```
Comments have been included to clarify the purpose and functionality of each function.

Read the depth file for isolate LC2434A1:
```
LC2434A1 <- read_depth('LC2434A1_sorted.depth')
```

Take a moment to examine the **per-site read depths per chromosome**. Please be patient, as plotting this information may take some time due to the volume of data involved.
```
plot_depth(LC2434A1)
```

This will produce an interactive plot. Hover over the plot to display the results at a certain point within the plot. Focus on the median depth per chromosome. Alternatively, we can visualize the distribution of read depths per chromosome:
```
hist_depth(LC2434A1)
```
❓Question 4.1: What insights do you gather when comparing this specific isolate's median depths per chromosome?
> 💡 Hint: compare chromosome 5 with the three other chromosomes

The previous figure gave you an idea of the trend. Let's throw some statistics in. 


# 3️⃣ Genome-wide median read depth

Calculate the median read depth across all positions in the genome:
```
LC2434A1.genome.median <- median(LC2434A1[,3])
LC2434A1.genome.median
```
This should output the following result:
```
[1] 52
```

This value (52) represents the median read depth across all genomic positions in the LC2434A1 isolate. This will serve as our baseline for normalizing chromosome-specific depths.

### STEP TWO: Median read depth per chromosome

Calculate the **median read depth per chromosome**:
```
LC2434A1.chr.median <- calc_somy(LC2434A1)
LC2434A1.chr.median
```

This should produce a table like this:
```
     Chromosome MedianDepth
1 LbrM_01_v4_35          49
2 LbrM_02_v4_37          46
3 LbrM_05_v4_38          76
4 LbrM_10_v4_47          46
```
Notice that most chromosomes have median depths in the mid- to upper 40s, but chromosome 5 (LbrM_05_v4_38) has a substantially higher median depth (76). This suggests that chromosome 5 might have a higher copy number than the other chromosomes.

### STEP THREE: Haploid chromosome copy number

Divide the chromosomal median read depths by the genome-wide median read depth to get the [haploid](https://www.genome.gov/genetics-glossary/haploid) chromosome copy numbers:
```
LC2434A1.chr.median$HaploidCN <- LC2434A1.chr.median$MedianDepth/LC2434A1.genome.median
LC2434A1.chr.median
```

The output should look like this:
```
     Chromosome MedianDepth HaploidCN
1 LbrM_01_v4_35          49 0.9423077
2 LbrM_02_v4_37          46 0.8846154
3 LbrM_05_v4_38          76 1.4615385
4 LbrM_10_v4_47          46 0.8846154
```

### STEP FOUR: Interpretation

The haploid copy number (HCN) values have important biological interpretations:
* A value of approximately 1.0 indicates a standard haploid copy number (expected in a balanced genome)
* Values significantly below 1.0 suggest potential deletions or loss of chromosomal material
* Values significantly above 1.0 suggest duplications or amplifications of chromosomal material

For the LC2434A1 isolate:

* Chromosomes 1, 2, and 10 have HCN values slightly below 1.0 (between 0.88 and 0.94), which is close to the expected value of 1.0.
* Chromosome 5 has an HCN of approximately 1.46, which is nearly 1.5 times the expected value, strongly suggesting additional copies of this chromosome. Can you guess how many copies of chromosome 5 the LC2434A1 isolate has, assuming the organism is normally diploid?

In Leishmania parasites, chromosomal copy number variations are common adaptations to environmental stresses and drug pressures or can be characteristic of specific strains. The elevated copy number of chromosome 5 in LC2434A1 may confer specific biological properties on this isolate.

Repeat these steps for isolates LC1408A1 and PER069A1 and fill in the following table:

Chromosome | LC2434A1 | LC1408A1 | PER069A1
-- | -- | -- | --
LbrM_01_v4_35 | | |
LbrM_02_v4_37 | | |
LbrM_05_v4_38 | | |
LbrM_10_v4_47 | | |

❓Question 4.2: What is the median read depth across the genome of LC1408A1?

❓Question 4.3: What is the median read depth for chromosomes 1 and 5 in isolate LC1408A1?

❓Question 4.4: Assuming [diploidy](https://www.genome.gov/genetics-glossary/Diploid), what is the copy number for chromosome 5 in LC1408A1?

❓Question 4.5: Which isolates and chromosomes show variation in chromosome copy number?
