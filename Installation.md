AtChem relies on the following dependencies:
* A Fortran compiler (e.g. gfortran, ifort)
* BLAS
* LAPACK
* numdiff
* CVODE library (part of the [SUNDIALS](https://computation.llnl.gov/projects/sundials) library)

The easiest way to get a working version of AtChem is the following:

1. If they aren't already installed, install BLAS and LAPACK (using `sudo apt-get install libblas-dev liblapack-dev` or equivalent on Linux; macOS should have them already installed at `/usr/lib/`).

2. Move to the directory where you want to download the AtChem repository.

3. `git clone https://github.com/AtChem/AtChem.git` (if using HTTPS) or `git clone git@github.com:AtChem/AtChem.git` (if using SSH). Alternatively, download the zip file from the master repository (https://github.com/AtChem/AtChem) and unzip it in a directory of choice.

4. `cd AtChem`

5. Edit `tools/install/install_cvode_linux.sh` (or `tools/install/install_cvode_osx.sh`) to set `FORT_COMP` to point to a Fortran compiler. Also edit the line `-DCMAKE_C_COMPILER:FILEPATH=gcc \` line if not using `gcc`. If LAPACK and BLAS are not in the default location (`/usr/lib/` on both Linux and macOS) then edit the `-DLAPACK_LIBRARIES` line.

6. Invoke `./tools/install_cvode_[linux/osx].sh /path/to/cvode/installation/destination`. Check that this worked, and you have a working CVODE installation at `/path/to/cvode/installation/destination/cvode`.

7. Edit `Makefile` (or `makefile.local`) to set the correct path to the CVODE libraries: `CVODELIB=/path/to/cvode/installation/destination/cvode/lib`

8. `./tools/build.sh mcm_subset.fac` will set up AtChem to use the contents of the input file `mcm_subset.fac` which is supplied as part of the repository.

9. `make; ./atchem` will run AtChem with default input and output directories.

10. `make test` will build and run the testsuite to ensure AtChem works as expected.

Each time that a different input `.fac` file is used, step 8 will need to be run before step 9. Edits to the source code just require the execution of step 9 to be reflected in the executable.

***

In order to contribute to the repository, please fork AtChem/AtChem to a local repository, make your edits on a branch, and then submit a pull request.