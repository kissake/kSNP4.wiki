# Overview

You may find that you can build this software from source using the following instructions.  This is not finished / released software, and if anything breaks, you get to keep both pieces.

If you have the build requirements satisfied, you should be able to run this software from source; it is just a bunch of shell, python and perl scripts after all.  That said, that use isn't supported, as the focus has been on portability and end-user ease-of-use / install, so the instructions below will generate binary executables and scripts that are quite platform-independent (no python, perl, or shell script features that require additional installs from a base OS install) on Linux.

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

# Ubuntu 16.04

The biggest challenge of this platform is the need for a specific version of pip3 (builtin python is 3.5, and pip version 21.0 dropped support for python 3.5).  Beyond that, the build of Perl Bio::<thing> related code is quite time consuming.

This is a solid platform to build from if you want compatibility across a wide range of future Linuxes.

## Ubuntu 16.04 base software / versions (fully patched):
* perl: 5.22.1
* python3: 3.5.2
* openssl: 1.0.2g

## Ubuntu 16.04 install additional setup:

`sudo apt-get install python3-biopython python3-pip bioperl libperl-dev git curl`

`sudo -H pip3 install pip==20.3.4`

`sudo -H pip3 install PyInstaller`

Note that a bunch of windows will probably pop up when pp is being installed.  This command takes some time to install all of these modules.

`sudo cpan install LWP::Simple Getopt::ArgvFile Module::ScanDeps Statistics::Distributions Net::FTP::Tiny pp` 

By contrast, this install takes forever.

`sudo cpan install Bio::Phylo::Forest`


## Instructions to build once the OS is configured to support building:

`git clone https://github.com/kissake/kSNP4/`

`cd kSNP4`

`make`



# Ubuntu 22.04:

## Ubuntu 22.04 base software / versions (fully patched):
* perl: 5.34.0
* python3: 3.10.4
* openssl: 3.0.2

## Ubuntu 22.04 install additional setup:
`sudo apt-get install python3-biopython python3-pip bioperl libperl-dev git curl`

`sudo -H pip3 install PyInstaller`

`sudo cpan install LWP::Simple`

`sudo cpan install Getopt::ArgvFile`

`sudo cpan install Module::ScanDeps`

`sudo cpan install Statistics::Distributions`

`sudo cpan install Bio::Phylo::Forest # This takes FOREVER.`

`sudo cpan install Net::FTP::Tiny`

`sudo cpan install pp`


## Instructions to build once the OS is configured to support building:

`git clone https://github.com/kissake/kSNP4/`

`cd kSNP4`

`make`

# Mac OS Sierra, x86_64 CPU

This info is presented both FYI, and as a somewhat extreme and contrived example.  I got this to work on a specific machine for some definition of work, and some definition of machine (where that definition includes the word "old").

Contrivances:  
 * This isn't my personal machine, so I've decided to work in a temporary directory where possible.  You will need to be able to compile things like Perl and Python, so there might be some further baseline (like XCode?) required to move very far.

 * This setup is designed to permit building a binary executable for the various kSNP4 components.  The intention is that these executables function on the platform it is built on, and possibly other related platforms.

Reasons you might choose to take steps like this:
 * Wanting to have a highly controlled / stable build platform
 * There isn't a compatible binary Python or Perl already installed on your system, and you can't install one systemwide yourself (not enough privileges)
 * You want to build binaries of the Perl and Python executables, rather than run them from source.
 * Masochism?

The Python and Perl code in kSNP4 is pretty flexible; the only issue I've repeatedly observed is related to which version of Python (3 vs. 2) is used, which depends on which versions of Python are installed, and how they are called.  Sadly there are platforms where version 3 is referenced as python, and others where it is not available as python (either because it is version 2 (older OSes), or out of stoic correctness (Debian)).

Put another way:  If you find yourself trying to do this, think for a minute about the life choices that led you to this place, and then...

## Download the software you'll need:

* Python: [3.8.15](https://www.python.org/ftp/python/3.8.15/Python-3.8.15.tgz)
* Perl: [5.36.0](https://www.cpan.org/src/5.0/perl-5.36.0.tar.gz)
* kSNP4: [Latest / tip](https://github.com/kissake/kSNP4/archive/refs/heads/@.zip)
* OpenSSL: [1.1.1q](https://www.openssl.org/source/openssl-1.1.1q.tar.gz) (this Mac comes with 0.9.8, which is too old for this Python)
* (Default / builtin bash is fine)


## Build the scripting languages

`mkdir /tmp/build`

`cd /tmp/build`

### OpenSSL

This is required

`cd /tmp/build`

`tar -xzf ~/Downloads/openssl-1.1.1q.tar.gz`

`cd openssl-1.1.1q`

`./config --prefix=/tmp/build`

`make`

`make install`

`cd ..`


### Python

`cd /tmp/build`

`tar -xzf ~/Downloads/Python-3.8.15.tgz`

`cd Python-3.8.15`

The --enable-shared option is maybe important for PyInstaller later, --with-openssl is to permit this Python to interact with the OpenSSL built earlier, and --enable-optimizations is just for giggles.  Don't use --enable-framework; it isn't appropriate for an isolated build, and it is in conflict with --enable-shared. 

`./configure --prefix=/tmp/build --enable-optimizations --with-openssl=/tmp/build --enable-shared` 

`make`

`make install`

`cd ..`

### Perl

`cd /tmp/build`

`tar -xzf ~/Downloads/perl-5.36.0.tar.gz`

`cd perl-5.36.0`

`./Configure -Dprefix=/tmp/build -d`

 * Press enter when prompted.

`make`

`make test` (takes a while)

`make install`


## Install the support modules that kSNP4 needs

First, set the path so that you can access the new software:

`export "PATH=/tmp/build:${PATH}"`

And then the LD_LIBRARY_PATH so that software can load the correct libraries:

`export LD_LIBRARY_PATH=/tmp/build/lib`


### Python pip

Note that PyInstaller is only required to build binary versions of the kSNP4 scripts; you don't need it to run them.

`pip3 install PyInstaller`

`pip3 install Bio`

### Perl CPAN

Note that pp is only required to build binary versions of the kSNP4 scripts; you don't need it to run them.

`cpan install LWP::Simple Getopt::ArgvFile Module::ScanDeps Statistics::Distributions Net::FTP::Tiny pp`

`cpan install Bio::Phylo::Forest`

`cpan install Bio::TreeIO`


## The good stuff: kSNP4

`unzip ~/Downloads/kSNP4--.zip`

`cd kSNP4--`

To some extent, you could be done here; you just need to make sure the first line of each script references the correct perl and python.  The rest of this is just designed to build binaries so you don't have to think about which perl or python is in your path, and which is first, etc.

So, let's carry on...

`make`










