AtChem has been tested and runs on Linux/Unix and on macOS. It requires a few external tools and libraries, some of which may already be installed.

## Fortran compiler

Atchem compiles with GNU gfortran (version 4.8.5) and with Intel ifort (version 17.0.1).

## BLAS and LAPACK libraries

BLAS and LAPACK are standard Fortran libraries for linear algebra. They are usually located in `/usr/lib/`. On Linux/Unix they can be installed using `sudo apt-get install libblas-dev liblapack-dev` (or equivalent, depending on the distribution).

## CVODE library

AtChem uses the CVODE library, which is part of the [SUNDIALS](http://computation.llnl.gov/projects/sundials) suite, to solve the system of ordinary differential equation (ODE). The current version of CVODE is 2.9.0 and can be installed using the scripts in `AtChem/tools/install/` (see [[Installation]]):

1. `cd AtChem`

2. Edit `tools/install/install_cvode_linux.sh` (or `tools/install/install_cvode_osx.sh`) to set `FORT_COMP` to point to a Fortran compiler. Also edit the line `-DCMAKE_C_COMPILER:FILEPATH=gcc \` line if not using `gcc`.  
If LAPACK and BLAS are not in the default location (`/usr/lib/` on both Linux and macOS) then edit the `-DLAPACK_LIBRARIES` line.

3. Run `./tools/install_cvode_[linux/osx].sh /path/to/cvode/installation/destination`. Check that this worked, and you have a working CVODE installation at `/path/to/cvode/installation/destination/cvode`.

## openlibm library

openlibm is a portable version of the libm library. Installing this and linking against it allows reproducible results by ensuring the same implementation of several mathematical functions across platforms.

Just run `./tools/install/install_open_libm .` from the main AtChem directory (note the dot in the command).

## numdiff (optional)

numdiff is a program used to compare files. It is required only for `make test`, which checks that AtChem has been properly installed (see [[Installation]] and [[Testsuite]]).

numdiff can be installed on the system (e.g., `sudo apt-get install numdiff`) or locally, in the `$HOME` directory, using the script in `AtChem/tools/install/` (see [[Installation]]):

1. Run `./tools/install_numdiff.sh /path/to/numdiff/installation/destination`.

2. Add `/path/to/numdiff/installation/destination/bin` to the user `$PATH`.