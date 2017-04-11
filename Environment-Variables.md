**Environment Variables** can be given a fixed (constant) value or be constrained (`CONSTRAINED`), in which case the corresponding data file must be in the `environmentalConstraints/` directory. Some variables can be calculated by the model (`CALC`) and some can be ignored (`NOTUSED`). The settings of the environment variables are set in the `modelConfiguration/environmentVariables.config` file.

Details of the environment variables, default values and acceptable settings are given below.

## Environment Variables (required)

### M

Number density of air (molecules cm-3)

* fixed value
* constrained
* calculated - requires PRESS set to constant value or CONSTRAINED

Default = 2.46e+19

### TEMP

Ambient temperature (K)

* fixed value
* constrained

Default value = 298

### PRESS

Ambient pressure (torr)

* fixed value
* constrained
* calculated - requires M set to constant value or CONSTRAINED **(not implemented)**

Default value = 101325

### RH

Relative humidity (%)

* fixed value
* constrained
* ignored

Default value = NOTUSED

### H2O

Water concentration (molecules cm-3)

* fixed value
* constrained
* calculated - requires RH set to constant value or CONSTRAINED

Default value = 2.46e+17

## DEC

Declination of the sun (radians)

* fixed value
* constrained
* calculated -- requires date, latitude, longitude

Default value = 0.41

## Environment Variables (optional)

### BOUNDARYLAYERHEIGHT

Allows user to set the boundary layer height (m) **currently in cm**

* fixed value
* constrained
* ignored

Default value = NOTUSED

### DILUTE

Dilution rate (s-1)

* fixed value
* constrained
* ignored

Default value = NOTUSED

### JFAC

Factor used to correct calculated photolysis rates e.g. to adjust for cloudiness

Can be calculated by comparing a measured photolysis rate to that calculated by the model (currently only works for JNO2) requires JFAC species to be set and constraining data for this photolysis rate to be provided

* fixed value
* constrained
* calculated

Default value = 1

### ROOFOPEN

Flag to turn photolysis rates ON or OFF

0=off, 1=on

* fixed value
* constrained

Default value = 0