## Table of Contents

- [SUNDIALS/CVODE compilation error](#sundialscvode-compilation-error)
- [Library-loading errors (macOS)](#library-loading-errors-macos)
- [Build error with MCM v3.3.1 mechanisms](#build-error-with-mcm-v331-mechanisms)

---

## SUNDIALS/CVODE compilation error

During the installation of **CVODE** (v2.9.0), compilation of the library may fail with the following error when newer versions of **CMake** are used:

```
CMake Error at CMakeLists.txt:26 (CMAKE_MINIMUM_REQUIRED):
  Compatibility with CMake < 3.5 has been removed from CMake.

  Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax
  to tell CMake that the project requires at least <min> but has been updated
  to work with policies introduced by <max> or earlier.

  Or, add -DCMAKE_POLICY_VERSION_MINIMUM=3.5 to try configuring anyway.
```

The reason is that **SUNDIALS** v2.7.0 (which includes CVODE v2.9.0) uses an older CMake configuration that is not compatible with CMake 4.x. Migration to newer versions of SUNDIALS will fix this issue, but the process is still ongoing. In the meantime, users can either try one of the following workarounds:

1. Install an older version of `cmake`
2. Add `-DCMAKE_POLICY_VERSION_MINIMUM=3.5` to the CMake configuration command. Note that this does not guarantee full compatibility and further build errors may occur.

---

## Library-loading errors (macOS)

When AtChem2 is run for the first time on macOS, it may abort with an error message similar to the following:

```
dyld: Library not loaded: @rpath/libsundials_cvode.2.dylib
Referenced from: /Users/username/AtChem2/./atchem2
Reason: image not found
Abort trap: 6
```

A similar error may occur during the installation of the **openlibm** library. The reason is that the dynamic linker (`dyld`) cannot locate a required shared library. This can happen when the directory containing the library is not included in the runtime library search path.

To resolve this issue, set `DYLD_LIBRARY_PATH` to the directory containing the required libraries. For example, if the CVODE libraries are installed in `$HOME/AtChem-lib/cvode/lib` run the following command in the terminal:

```
export DYLD_LIBRARY_PATH="$HOME/AtChem-lib/cvode/lib"
```

The change only applies to the current terminal session. To make it persistent, add the command to `.bash_profile` or `.profile` (depending on the shell configuration).

Advanced users may prefer to configure the runtime search path (`rpath`) to locate the required libraries. In the case of CVODE, the libraries are: `libsundials_cvode.2.dylib`, `libsundials_fvecserial.2.dylib`, `libsundials_vecserial.2.dylib`. See the accepted answer in [this Stack Overflow post](https://stackoverflow.com/questions/17703510/dyld-library-not-loaded-reason-image-not-loaded) for more details.

---

## Build error with MCM v3.3.1 mechanisms

Some chemical mechanisms downloaded from the older (pre-2023) MCM v3.3.1 website may fail to convert from FACSIMILE to a Fortran-compatible format. This causes the build process to fail with an error message similar to the following:

```
Reading input file
looping over inputted RO2s
Traceback (most recent call last):
  File "./build/mech_converter.py", line 503, in <module>
    main()
  File "./build/mech_converter.py", line 498, in main
    convert(input_filename, mech_dir, mcm_dir)
  File "./build/mech_converter.py", line 281, in convert
    new_rhs = tokenise_and_process(value, variablesDict)
  File "./build/mech_converter.py", line 94, in tokenise_and_process
    new_rhs += 'q(' + str(variablesDict[varname]) + ')'
KeyError: 'NO'
```

The error is caused by the following lines in the `Complex reactions` section of the `.fac` file:

```
KNO = KRO2NO*NO ;
KHO2 = KRO2HO2*HO2*0.706 ;
KRO2 = 1.26D-12*RO2 ;
KNO3 = KRO2NO3*NO3 ;
KTR = KNO + KHO2 + KRO2 + KNO3 ;
K16ISOM = (KTR*5.18D-04*EXP(1308/TEMP)) + (2.76D07*EXP(-6759/TEMP)) ;
```

The `K16ISOM` rate coefficient is part of **CRI**, the reduced version of the MCM (http://cri.york.ac.uk/), and was inadvertently included in the MCM database. <u>The issue was resolved with the launch of the new MCM website in 2023</u>. Therefore, the simplest solution is to download the chemical mechanism again, run `make clean` from the _Main Directory_, and rebuild the model.

However, the error may still occur in some legacy `.fac` files. In this case, the recommended workaround is to delete or comment out the lines shown above (using the comment marker  `*`) in the `.fac` file, then rerun the `build_atchem2.sh` script.
