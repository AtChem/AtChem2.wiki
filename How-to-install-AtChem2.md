
## Requirements

* Fortran compiler: GNU `gfortran` or Intel `ifort`
* Python, cmake, Ruby (optional)
* BLAS and LAPACK

## Install the dependencies

The dependencies are installed using the scripts in the `tools/install/` directory

* CVODE and openlibm
  ```
  ./tools/install/install_cvode.sh ~/atchem-libraries/
  ./tools/install/install_openlibm.sh ~/atchem-libraries/
  ```
* numdiff (optional)
  ```
  ./tools/install/install_numdiff.sh ~/atchem-libraries/numdiff/
  PATH=$PATH:$HOME/atchem-libraries/numdiff/bin
  ```
* FRUIT (optional)
  ```
  ./tools/install/install_fruit.sh ~/atchem-libraries/
  ```




