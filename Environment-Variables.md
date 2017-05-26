**Environment Variables** can be given a fixed (constant) value or be constrained (`CONSTRAINED`), in which case the corresponding data file must be in the `environmentalConstraints/` directory. Some variables can be calculated by the model (`CALC`) and some can be not used (`NOTUSED`).

By default, most environment variables are set to a fixed value (corresponding to Standard Conditions) or to `NOTUSED`. These settings can be modified in the `modelConfiguration/environmentVariables.config` file. 

Standard Conditions:  
Temperature = 25C  
Pressure = 1 atm  
Relative Humidity = 50%  
Day, Month = 21 June

Details of the environment variables, default values and acceptable settings are given below.

## Environment Variables (required)

### M

Number density of air (molecules cm-3).

* fixed value - requires **PRESS** set to CALC
* constrained - requires **PRESS** set to CALC
* calculated - requires **PRESS** set to fixed value or CONSTRAINED

Default fixed value = 2.46e+19

### TEMP

Ambient temperature (K).

* fixed value
* constrained

Default fixed value = 298.15

### H2O

Water concentration (molecules cm-3).

* fixed value
* constrained
* calculated - requires **RH** and **PRESS** set to fixed value or CONSTRAINED

Default fixed value = 3.91e+17

## DEC

Sun declination (radians) is the angle between the center of the Sun and Earth's equatorial plane.

* fixed value
* constrained
* calculated - requires **DAY, MONTH**

Default fixed value = 0.41

## Environment Variables (optional)

### PRESS

Ambient pressure (mbar).

* fixed value - requires **M** set to CALC
* constrained - requires **M** set to CALC
* calculated - requires **M** set to fixed value or CONSTRAINED

Default = NOTUSED (-1)

### RH

Relative humidity (%). It is required only if **H2O** is set to CALC.

* fixed value
* constrained
* not used

Default = NOTUSED (-1)

### BLHEIGHT

Boundary Layer height. It is required only if the model includes emission or deposition processes. It can be in meters or centimeters, depending on how those processes are parametrized in the mechanism file.

* fixed value
* constrained
* not used

Default = NOTUSED (-1)

### DILUTE

Dilution rate (s-1).

* fixed value
* constrained
* not used

Default value = NOTUSED  (-1)

### JFAC

Factor used to correct calculated photolysis rates (e.g. to adjust for cloudiness). JFAC can be calculated by comparing a measured photolysis rate to that calculated by the model. This currently only works for jNO2 and requires a JFAC species to be set in `modelConfiguration/JFacSpecies.config` and constraining data for this photolysis rate (J4) in the `environmentConstraints/` directory.

* fixed value
* constrained
* calculated

Default fixed value = 1

### ROOFOPEN

Flag to turn photolysis rates ON (1) or OFF (0).

* fixed value
* constrained

Default fixed value = 1