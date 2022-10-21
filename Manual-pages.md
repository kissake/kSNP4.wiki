Manual pages in the style of man(1)

# find_snps (1)

## NAME

**find_snps** - Identify all kmers that represent likely single-nucleotide polymorphisms (SNPs) between supplied genomes.

## SYNOPSIS

### Usage: 
**find_snps** [**-h**] [**--fasta-suffix** _FASTA_SUFFIX_] [**--snp-suffix** _SNP_SUFFIX_] [**--snps-all** _SNPS_ALL_] [**--debug**] [**--info**] [**--quiet**] _filteredGenome_ _filteredGenome_ [_filteredGenome_ ...]

## DESCRIPTION

### Overview

Takes a set (or matching subset) of kmers associated with two or more genomes, and produces two output files for each genome containing a list of SNPs found within that genome.  One output is in a FASTA style file format (suitable for e.g. MUMmer), the other is in a SNPs style file format (suitable for concatenating with similar files).

Optionally, the program can accept a set of SNPs found earlier, presumably from different genomes, and determine if there are kmers in any supplied genome data that are polymorphic to those previously found SNPs.

### Options

* **filteredGenome** - Filename of a file containing canonical kmers associated with a genome.  This file need not represent all of the kmers associated with the genome, as long as it is certain to contain all kmers that could belong to a given SNP (see **[Kmer Filtering](https://github.com/kissake/kSNP4/wiki/Manual-pages#kmer-filtering--partitioning)** discussion below).  One way to achieve that is by ensuring all kmers with the same prefix (one that is short enough that it does not contain the central nucleotide) are in the same file.

* **--fasta-suffix** FASTA_SUFFIX - This is the suffix to append to the filename provided in filteredGenome for the corresponding FASTA style output.

* **--snp-suffix** SNP_SUFFIX - This is the suffix to append to the filename provided in filteredGenome for the corresponding SNPs style output.

* **--snps-all** SNPS_ALL - If you have a pre-existing set of SNPs that you are interested in testing against the kmers to be provided, you can provide them using this argument.  These SNPs should be filtered in the same way that the input kmers are (see **[Kmer Filtering](https://github.com/kissake/kSNP4/wiki/Manual-pages#kmer-filtering--partitioning)** discussion below)
 
* **--debug** - This option causes find_snps to provide verbose information about the processing of kmers into SNPs.  This may be useful for identifying issues within the program (but it may not).

* **--info** - This option causes find_snps to provide status information as it processes SNPs.  This is the level that kSNP4 uses as of this writing.

* **--quiet** - Only alert to warning / unexpected occurrences; otherwise, should produce no output on the terminal.

* **-h** - A brief summary of program options.

### Kmer Filtering / Partitioning

This program is single-threaded.  However, the data to be processed can be partitioned so that this program can be run multiple times in parallel, to achieve significant performance gains and to limit resource usage.

For correct function, _all_ kmers that could be associated with a given SNP _must_ be in the same call to find_snps in order for the program to operate correctly.  This means that if you are partitioning the kmer data into multiple files, you must not split across the central nucleotide (e.g. AAA**A**AAA must be in the same run of find_snps as AAA**T**AAA).

This means that if you are filtering kmers into partitions or buckets based on being in the same prefix (e.g. all kmers starting with AAA in the same bucket), that prefix must NOT include the central nucleotide (i.e. for the example of AAA**T**AAA, the prefix _cannot_ be AAAT because that would put this kmer in a different partition / bucket from AAA**A**AAA).

### Resources

CPU is the typical bottleneck when running this program, but two other resources are worth discussing:

#### File handles

This program will write data to two files for every genome it is processing.  These files are all opened and being written to at the same time.  When working with a large number of genomes (typically over a hundred), this can exceed (has exceeded) the maximum number of open files (file handles) set by the operating system for some users.

This limit may be adjustable using a command similar to this one (which will push this problem into the range of 5000 genomes, beyond where we have tested):

`ulimit -n 10240`

The actual limits imposed by your operating system may well be configurable in other ways, and you are encouraged to research this issue if you expect that you might hit some of these limits.

#### Memory

This program will hold all potential SNPs in memory, which means that the memory usage is likely proportional to the total number of unique kmers within all genome files provided on the commandline.

This program will perform sub-optimially if there is not enough memory and some of the used memory is paged out to disk (swapped out).

If you observe swapping or particularly poor performance of this program, you may try using smaller kmer partitions (see **[Kmer Filtering](https://github.com/kissake/kSNP4/wiki/Manual-pages#kmer-filtering--partitioning)** above)

## EXAMPLES

`find_snps --info --fasta-suffix .SNPs.fasta --snp-suffix .SNPs kmers.fsplit0.part6 kmers.fsplit1.part6 kmers.fsplit2.part6 kmers.fsplit3.part6 kmers.fsplit4.part6 kmers.fsplit5.part6 kmers.fsplit6.part6 kmers.fsplit7.part6 kmers.fsplit8.part6 kmers.fsplit9.part6`


## SEE ALSO

* kSNP4
* ulimit
* get_filtered_kmers
* partition_kmers


# partitionKmers (1)

## NAME

**partitionKmers** - Separate kmers in an input file into a arbitrary number of different output files such that each output file will cover a subset of potential SNPs completely.

## SYNOPSIS

### Usage

**partitionKmers** [**-h**] [**--partition** _PARTITION_] [**--suffix** _SUFFIX_] [**--col** _COL_] [**--debug**] **kmerFile** [**kmerFile** ...]

## DESCRIPTION

### Overview

Take input files containing lists of kmers and distribute their contents line-by-line to different sub-files 
(buckets) based on the kmer value, such that like kmers are in the same bucket.

### Options

* **kmerFile** - The input file to be filtered into multiple partitions.

*  **--partition** PARTITION - The partition file contains (one-per-line) the kmer prefix to use as the divider between files.  If this option is not provided, partitions will be read from standard input.

*  **--suffix** SUFFIX - The suffix to use before the number indicating which part is being output.

*  **--col** COL - The (whitespace separated) column where kmers are to be found in each line of input data. Data will be partitioned based on the value of this column.

* **--debug** - Output diagnostic data to the screen using STDERR.

* **-h**, **--help** - Show a brief usage and help message and exit

### Details

The partition file is a list of kmer prefixes, with one fewer lines than the total number of output files.

The input file is arbitrary line-based records, with a kmer in a defined whitespace separated column.

partition_kmers will read each input file line (record), locate the kmer within the line, determine which partition it belongs in (which kmer prefix from the partition file it is less than, if any), and write the entire line (record) to the output file with the name: <input file><suffix><count>, where <count> is a zero indexed identifier of the largest prefix it is less than (if the prefixes are counted in sorted order)

### Note

A partition file must not provide separators of length greater than (k/2)-1 for k length kmers.  Failing to observe this limit will likely result in kmers from the same SNP being sorted into different output files, which will likely be an error.

## EXAMPLE

To partition the file fsplit0.kmer into fsplit0.kmer.part0 and fsplit0.kmer.part1, given the file partition.txt that consists of a single line with the value 'CACCGTACAT':

**partitionKmers** **--partition** partitions.txt **--suffix** .part kmers.fsplit5

## SEE ALSO

* kSNP4
* find_snps
* guess_partitions
