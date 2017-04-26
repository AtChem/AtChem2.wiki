AtChem requires the following dependencies:

* A Fortran compiler (e.g. gfortran, ifort)
* BLAS & LAPACK
* CVODE library (part of the [SUNDIALS](https://computation.llnl.gov/projects/sundials) library)
* numdiff (optionally)

To install the dependencies, see the instructions on the [[Dependencies]] page:

The easiest way to get a working version of AtChem is the following:

1. Move to the directory where you want to download the AtChem repository.

2. `git clone https://github.com/AtChem/AtChem.git` (if using HTTPS) or `git clone git@github.com:AtChem/AtChem.git` (if using SSH). Alternatively, download the zip file from the master repository (https://github.com/AtChem/AtChem) and unzip it in a directory of choice.

3. `cd AtChem`

4. Edit `Makefile` (or `makefile.local`) to set the correct path to the CVODE libraries: `CVODELIB=/path/to/cvode/installation/destination/cvode/lib` (see [[Dependencies]]).

5. `./tools/build.sh mcm_subset.fac` will set up AtChem to use the contents of the input file `mcm_subset.fac` which is supplied as part of the repository.

6. `make; ./atchem` will run AtChem with default input and output directories.

7. `make test` will build and run the testsuite to ensure AtChem works as expected.

Each time that a different input `.fac` file is used, step 5 will need to be run before step 6. Edits to the source code just require the execution of step 6 to be reflected in the executable.

***

In order to contribute to the repository, please fork AtChem/AtChem to a local repository, make your edits on a branch, and then submit a pull request.