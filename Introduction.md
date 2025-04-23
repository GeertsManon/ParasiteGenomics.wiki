In this tutorial, you will analyze three DNA samples, each of which has been whole-genome sequenced on an Illumina HiSeq sequencing machine, generating short paired-end sequences. After mapping the reads against the reference genome, you will identify copy number variations (on a local and chromosomal level) based on read depths.
The three isolates were typed as:
species | isolate 
-- | -- 
L. braziliensis | PER069A1
L. peruviana | LC2434A1
L. braziliensis x L. peruviana hybrid | LC1408A1

This tutorial is based on the [published work of Dr. Frederik Van Den Broeck and colleagues](https://www.pnas.org/doi/full/10.1073/pnas.1920136117).

# Getting started

Go to [OpenOnDemand](https://ondemand.hpc.kuleuven.be/) and launch an "Interactive Shell" with the following parameters:

<img width="700" alt="image" src="https://github.com/user-attachments/assets/b1459d35-a48f-4be8-aa0d-4b167f0afb43" /> <img width="530" alt="image" src="https://github.com/user-attachments/assets/6c20b5ed-83d5-4c2a-bd49-99d0e0ae1da2" />

Once your job has been accepted, go to your data directory and make a new directory for today's lecture:
```
cd $VSC_DATA
mkdir ParasiteGenomics
```

Move to the `ParasiteGenomics` directory:
```
cd ParasiteGenomics
```

Create soft links of all the data into the `ParasiteGenomics` directory (current directory is specified with a `.`):
```
ln -s /data/leuven/347/vsc34774/ParasiteGenomics/* .
```

A **soft link** (symbolic link or symlink) is a special file system pointer that references another file or directory. Created with the `ln -s` command, these pointers redirect to the target location when accessed. Unlike regular files, soft links don't contain the actual data but simply store the path to the original file.

Soft links offer several important advantages in file system management. They help maintain storage efficiency by **avoiding file duplication** (with the `cp` command) and **saving valuable disk space**. 

> For example, in a classroom with approximately 45 students, instead of each student having their own copy of a large dataset (which would multiply storage requirements by 45), each student can have a soft link pointing to a single shared file. This means all 45 students can access and work with the same data while consuming only 1/45th of the storage space that would be required if everyone had their own physical copy.

Another valuable benefit of soft links is their data safety feature. Suppose you accidentally run a destructive command like `rm *` (please don't) in a directory containing soft links, only the symbolic links are deleted. In that case, the original files remain safely intact in their source locations. This provides an additional layer of protection against unintended data loss.

Check the content of the `ParasiteGenomics` directory:
```
tree
```

Finally, load the following [modules](https://docs.vscentrum.be/compute/software/module_system_basics.html) required for this tutorial:
```
module load cluster/genius/login
module load SAMtools/1.13-GCC-10.3.0
module load BWA/0.7.17-GCC-10.3.0
```