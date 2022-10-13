# Installing kSNP

Fundamentally, the kSNP binary package is a bunch of programs.  They can be anywhere on the system where you can reference them from the commandline (or a program?)

That said, the canonical location for their install is: /usr/local/kSNP4pkg

## The basic instructions for installing kSNP4:
* Unzip kSNP4.zip:

`unzip kSNP4.zip`
* Copy the resulting folder into place (presumably using sudo, as /usr/local/ is typically restricted so that only the admin can make changes there):

`sudo cp kSNP4 /usr/local/kSNP4pkg`
* And finally, set your PATH so that the new folder is included so that you can run the fancy new kSNP commands:
`export PATH="/usr/local/kSNP4pkg:${PATH}"`

* You probably want to add the last command to the end of the file named ~/.profile so that kSNP is in your PATH the next time you log in also.

## Other approaches that are available:

There is an installkSNP script included in the package, and it can perform installation steps on your behalf.