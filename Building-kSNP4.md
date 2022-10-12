# Overview

You may find that you can build this software from source using the following instructions.  This is not finished / released software, and if anything breaks, you get to keep both pieces.

The output of this process is multifold:
* A 'binaries' subdirectory with files that should be portable to systems that don't have anywhere near the setup required for the build system described below.
* A file named kSNP4.zip that has those binaries packaged with an installer.
* A script named RunExamples.sh that, when run with kSNP4 binaries in the path and with the Examples.zip file expanded into the current working directory, will run kSNP4 on that example data.  I use this for basic testing.
* Some other stuff (*waves hands*)

Some of the binary software for the binary distribution comes from other sources rather than built.  In particular / specifically:
* jellyfish
* mummer
* parsimonator
* FastTreeMP
* consense

Where possible I have tried to make it possible to build these binaries from their corresponding source, but that's a slightly hairier problem and hasn't been the focus.

## Ubuntu 16.04

### Ubuntu 16.04 base software / versions (fully patched):
* perl: 5.22.1
* python3: 3.5.2
* openssl: 1.0.2g

### Ubuntu 16.04 install additional setup:

`sudo apt-get install python3-biopython python3-pip bioperl libperl-dev git curl`

`sudo -H pip3 install pip==20.3.4`

`sudo -H pip3 install PyInstaller`

`sudo cpan install LWP::Simple`

`sudo cpan install Getopt::ArgvFile`

`sudo cpan install Module::ScanDeps`

`sudo cpan install Statistics::Distributions`

`sudo cpan install Bio::Phylo::Forest # This takes FOREVER.`

`sudo cpan install Net::FTP::Tiny`

`sudo cpan install pp`


### Instructions to build once the OS is configured to support building:

`git clone https://github.com/kissake/kSNP4/`

`cd kSNP4`

`make`



## Ubuntu 22.04:

### Ubuntu 22.04 base software / versions (fully patched):
* perl: 5.34.0
* python3: 3.10.4
* openssl: 3.0.2

### Ubuntu 22.04 install additional setup:
`sudo apt-get install python3-biopython python3-pip bioperl libperl-dev git curl`

`sudo -H pip3 install PyInstaller`

`sudo cpan install LWP::Simple`

`sudo cpan install Getopt::ArgvFile`

`sudo cpan install Module::ScanDeps`

`sudo cpan install Statistics::Distributions`

`sudo cpan install Bio::Phylo::Forest # This takes FOREVER.`

`sudo cpan install Net::FTP::Tiny`

`sudo cpan install pp`


### Instructions to build once the OS is configured to support building:

`git clone https://github.com/kissake/kSNP4/`

`cd kSNP4`

`make`














