Welcome to the skidad r-plugin wiki!
Forked from jenkinsci/r-plugin to work on implementing minor tweaks:

* Ability to specify where R is installed, E.G. an RPATH, on a job by job basis, with a configurable default. Needs to be able to read system and jenkins environment for such things as r version, eg R-3.1.3
* Ability to be able to specify Rscript command line parameters. For example, --default-packages=
* Make sure R process is killed when jenkins job is killed

Intention is to push back to jenkinsci if I manage to get tweakes working solidly.

Derek Brown 2015-09-11