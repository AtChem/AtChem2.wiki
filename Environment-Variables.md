**Environment Variables** can be given a fixed (constant) value or be prescribed (`CONSTRAINED`), in which case the corresponding data file must be in the `environmentalConstraints/` directory. Some variables can be calculated by the model (`CALC`) and some can be ignored (`NOTUSED`). The settings of the environment variables are set in the `modelConfiguration/environmentVariables.config` file.

Details of the environment variables, default values and acceptable settings are given below.

## Environment Variables (required)

### M

Number density of air (molecules cm-3)

* fixed value
* prescribed
* calculated
* ignored

Cannot be NOTUSED

Default = 2.60e+19

### TEMP

Ambient temperature (K)

Must be provided as a fixed value or constrained. CANNOT be calculated or NOTUSED Default value=281.95

### PRESS

Ambient pressure (torr)

Cannot be calculated. Default value= NOTUSED

### RH

Relative humidity

Cannot be calculated but can be NOTUSED provided H2O is given (%) Default value= NOTUSED

### H2O

Water concentration (molecules cm-3)

Can be calculated, requires relative humidity to be provided

Can be NOTUSED provided RH is given

Default value=3.06e+17

## DEC

Declination of the sun (radians)

Can be calculated, requires date to be provided

Cannot be set to "NOTUSED", must be fixed, constrained or calculated.

Default value=0.28782328e+00

## Environment Variables (optional)

### BOUNDARYLAYERHEIGHT

Allows user to set the boundary layer height

Cannot be calculated. Default value= NOTUSED

### DILUTE

Dilution rate (s-1)

Cannot be calculated. Can be NOTUSED Default value= 6.77E-6

### JFAC

Factor used to correct calculated photolysis rates e.g. to adjust for cloudiness

Can be calculated by comparing a measured photolysis rate to that calculated by the model (currently only works for JNO2) requires JFAC species to be set and constraining data for this photolysis rate to be provided

Default value=NOTUSED

### ROOFOPEN

Flag to turn photolysis rates on or off 0=off, 1=on.

Cannot be calculated. Can be NOTUSED. Default value is 1


* fixed value
* prescribed
* calculated
* ignored