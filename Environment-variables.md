Can be given a fixed value or constrained to a data file provided in the environmental constraints zip file (set value to CONSTRAINED). Some variables (specified below) can be ignored (set value to NOTUSED). Some environmental variables can also be calculated by the model. To use this feature the value should be set to CALC and the necessary additional inputs must be given; details of required inputs are given below.

## Required Environment variables

**M**: Number of air molecules (molecules cm-3)

Can be calculated, requires temperature and pressure to be provided

Cannot be NOTUSED

Default value=2.60e+19

**TEMP**: Temperature (K)

Must be provided as a fixed value or constrained. CANNOT be calculated or NOTUSED Default value=281.95

Pressure: Torr
Cannot be calculated. Default value= NOTUSED

**RH**: Relative humidity

Cannot be calculated but can be NOTUSED provided H2O is given (%) Default value= NOTUSED

**H2O**: Water concentration (molecules cm-3)

Can be calculated, requires relative humidity to be provided

Can be NOTUSED provided RH is given

Default value=3.06e+17

**DEC**: Declination of the sun (radians)

Can be calculated, requires date to be provided

Cannot be set to "NOTUSED", must be fixed, constrained or calculated.

Default value=0.28782328e+00

## Optional Environment variables

**BOUNDARYLAYERHEIGHT**: Allows user to set the boundary layer height

Cannot be calculated. Default value= NOTUSED

**DILUTE**: Dilution rate (s-1)

Cannot be calculated. Can be NOTUSED Default value= 6.77E-6

**JFAC**: Factor used to correct calculated photolysis rates e.g. to adjust for cloudiness

Can be calculated by comparing a measured photolysis rate to that calculated by the model (currently only works for JNO2) requires JFAC species to be set and constraining data for this photolysis rate to be provided

Default value=NOTUSED

**ROOFOPEN**: Flag to turn photolysis rates on or off 0=off, 1=on.

Cannot be calculated. Can be NOTUSED. Default value is 1
