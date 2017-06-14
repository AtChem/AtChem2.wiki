AtChem requires the following dependencies:

* Fortran compiler
* BLAS & LAPACK
* CVODE library
* openlibm library (optional, but recommended for reproducibility, and necessary for tests to pass)
* numdiff (optional)

Some of these dependencies may already be installed on your system. If not, see the instructions on the [[Dependencies]] page.

The easiest way to get a working version of AtChem is the following:

1. Move to the directory where you want to download the AtChem repository.

2. Call `git clone https://github.com/AtChem/AtChem.git` (if using HTTPS) or `git clone git@github.com:AtChem/AtChem.git` (if using SSH).  
Alternatively, download the zip file from the [master repository](https://github.com/AtChem/AtChem) and unzip it in a directory of choice.

3. `cd AtChem`

4. Edit `Makefile` (or `makefile.local`) to set the correct path to the CVODE libraries: `CVODELIB=/path/to/cvode/installation/destination/cvode/lib` (see [[Dependencies]]).

5. Run `./tools/build.sh mcm_subset.fac` to set up AtChem to use the the input file `mcm_subset.fac`, supplied as part of the repository for testing purposes.

6. Call `make test` to build and run the [[Testsuite]] and ensure that AtChem works as expected (N.B.: this requires numdiff to be installed, see [[Dependencies]]).

7. To compile and run AtChem with default input and output configuration use `make; ./atchem`.

Each time that a different input `.fac` file is used, step 5 will need to be run before step 7. Edits to the source code just require the execution of step 7 to be reflected in the executable.
