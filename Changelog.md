# Changes for version 4.0

* Rewriting primary script from Tcsh to Bash.

  * Intent: Easier to access for both contributors, familiarize JN with the tool, as he is a new contributor.
  * Practical impacts:
    * Improved control over I/O / UI.
    * Greater developer confidence and efficiency (me)
    * Some gain in readability and debugging through reduced code repetition (specifically in phylogenic tree generation)
* Improved UI.
  * The output of kSNP is now much cleaner, and it is clear what step is in progress at any given time, as well as how much time is spent in any given step.  Further, the default output likely fits on one terminal screen.
  * A debug mode is provided that provides elaborate information on what operations kSNP is performing, and what the results of those operations are.
  * Syntax errors result in a comprehensive description of correct usage of the program.
* Rewriting some Perl scripts in Python
  * Intent: Make the software easier to maintain, performance improvements.
  * Practical impacts:  
    * Generally not obvious.  Some performance gain, but not obviously impactful.
    * Some new scripts have builtin command-line help available with –help, or when an error in syntax is observed.
    * Statistics on kmer counts from jellyfish are significantly more efficient because:
      * For all cases we avoid having to read the jellyfish data back from disk in order to parse the data to calculate statistics.
      * For a common case (complete genomes) we avoid pre-processing the data at all, and avoid performing any costly statistics library functions across the entire dataset.
      * For the less common case (contigs / scaffolds?), use original algorithms (no reduction in performance).
* Change to an upgraded version of Jellyfish
  * Intent: Remove kmer length limitations in previous version, simplify code for working with Jellyfish outputs, limit use of legacy / less well supported code.
  * Practical impacts: Code for working with Jellyfish outputs more complicated (oops), kmer length limitation of 32 seems unimportant for this application (oops).  Collected statistics suggest that newer versions of jellyfish not faster (and in at least one case pathologically slower) (oops)
* Better partitioning of kmer data
  * Intent
    * More granular (no longer limited to powers of two # of partitions)
    * Better balanced in terms of size (permits more efficient use of resources)
  * Effect
    * Number of partitions can be limited to reduce overhead of process creation.
    * Partition size can be controlled to ensure entire partition can fit in RAM (avoid swap)
    * Size of partitions is much more balanced, meaning CPU utilization is more consistent.
* Pipelining SNP detection.
  * Intent: 
    * Avoid having to write data to disk and immediately read it back from disk for a subsequent step.  
    * Benefit from maintaining data in memory between steps (avoid having to rebuild large data structures repeatedly)
    * Benefit from improved data structure(s) that permit swift calculation of SNPs.
  * Effect:
    * Significant improvement in speed of SNP detection step(s).
    * Significant reduction in number of processes required.
    * Significant improvement in CPU usage / efficiency.
* Remove extraneous steps
  * Intent:  Improve performance by avoiding unnecessary work / computation.
  * Effect:  Speed was improved by removing a few sort steps that could be efficiently worked around using available memory or other resources.
* Better integration with NCBI as a data source. (BH)
* Updated Kchooser4 (BH)
* New tools for acquiring genome data: parseNCBIcsv, getFastaGenomes, parseViralNCBIcsv (BH)
* Support newer and wider variety of platforms.
  * Now support multiple generations and multiple families of Linux distributions.
  * (Mac?)
* Update documentation (BH)
* Create a stable / consistent build process.
* Make the source code more accessible.
* Added comments.
