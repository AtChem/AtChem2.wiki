**Environment Variables** can be given a fixed (constant) value or be constrained (`CONSTRAINED`), in which case the corresponding data file must be in the `environmentalConstraints/` directory. Some variables can be calculated by the model (`CALC`) and some can be ignored (`NOTUSED`).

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

* fixed value
* constrained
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

Ambient pressure (torr).

* fixed value
* constrained
* ignored

Default value = NOTUSED

### RH

Relative humidity (%)

* fixed value
* constrained
* ignored

Default value = NOTUSED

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