
Environment variables

These can be given a fixed value or constrained to a data file provided in the environmental constraints zip file (set value to CONSTRAINED). Some variables (specified below) can be ignored (set value to NOTUSED). Some environmental variables can also be calculated by the model. To use this feature the value should be set to CALC and the necessary additional inputs must be given; details of required inputs are given below.

M: Number of air molecules (molecules cm-3)

Can be calculated, requires temperature and pressure to be provided

Cannot be NOTUSED

Default value=2.60e+19

TEMP: Temperature (K)

Must be provided as a fixed value or constrained. CANNOT be calculated or NOTUSED Default value=281.95

Pressure: Torr
Cannot be calculated. Default value= NOTUSED

RH: Relative humidity

Cannot be calculated but can be NOTUSED provided H2O is given (%) Default value= NOTUSED

H2O: Water concentration (molecules cm-3)

Can be calculated, requires relative humidity to be provided

Can be NOTUSED provided RH is given

Default value=3.06e+17

DEC: Declination of the sun (radians)

Can be calculated, requires date to be provided

Cannot be set to "NOTUSED", must be fixed, constrained or calculated.

Default value=0.28782328e+00

BOUNDARYLAYERHEIGHT: Allows user to set the boundary layer height

Cannot be calculated. Default value= NOTUSED

DILUTE: Dilution rate (s-1)

Cannot be calculated. Can be NOTUSED Default value= 6.77E-6

JFAC: Factor used to correct calculated photolysis rates e.g. to adjust for cloudiness

Can be calculated by comparing a measured photolysis rate to that calculated by the model (currently only works for JNO2) requires JFAC species to be set and constraining data for this photolysis rate to be provided

Default value=NOTUSED

ROOFOPEN: Flag to turn photolysis rates on or off 0=off, 1=on.

Cannot be calculated. Can be NOTUSED. Default value is 1
Model Parameters

Number of steps and step size: The total time of the model run is determined by the number of steps and the step size. The step size controls how often the concentration output is produced. To run a model for 2 hours with output every 5 minutes would require a step size 300s and 24 steps

Max nr. of constrained species and Max. nr of constrained species:

These control the maximum size of a constraint file and maximum number of constrained species and can usually be left as the default values

Rates output step size: Frequency of output for the production and loss rates (seconds)

Model start time: Seconds. If using constraining data the model start time must be within the range of the constraint data and the total run time of the model (determined by the number of steps and the step size) must give a model end time which is also within the range of the constraining data.

Jacobian output step size: This function is no longer available due to problems caused by the large output files created.

Latitude and longitude: Should be set to the location of the experiment

Day, month and year: Should be set to the date of the experiment

Inst. Rates output step size: Frequency of output for the instantaneous rates for every reaction in the model (seconds). The output is produced as 1 file for each step and the name of the file corresponds to the time in seconds
Other

Job name – Only use A-Z0-9_– characters and do not use spaces. The server will append an integer to the name to ensure that each job has a unique ID.

Description – this can be used to record any information you like about the model and is optional.

JFAC species: Used to compare a constrained photolysis rate to the photolysis rate calculated by the model. The factor by which they differ is used to correct the other calculated photolysis rates.

Production and Loss rates output: These are used to specify which species the production and loss rates should be output for.
